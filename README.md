# Comtexia

<p align="center">
  <img src="doc/images/ComtexiaLogo.png" alt="Comtexia" width="300"/>
  &nbsp;&nbsp;&nbsp;
  <img src="doc/images/ComtexiaUI.png" alt="Comtexia interface" width="540"/>
</p>

**Comtexia** is a full-stack comic and manga translation application. It detects speech bubbles, reads text with OCR, translates it with your choice of AI engine, removes the original text with inpainting, and renders the translation back onto the page — all in one automated pipeline. A built-in Qt desktop editor lets you fine-tune every region after translation.

<table align="center">
  <tr>
    <th align="center">Japanese → English</th>
    <th align="center">Korean → English</th>
    <th align="center">Chinese → English</th>
  </tr>
  <tr>
    <td align="center">
      <img src="doc/images/gojo_jp.jpg" alt="Japanese original" width="220"/>
      <img src="doc/images/gojo_en.jpg" alt="English translation" width="220"/>
    </td>
    <td align="center">
      <img src="doc/images/sololeveling_kr.jpg" alt="Korean original" width="220"/>
      <img src="doc/images/sololeveling_en.jpg" alt="English translation" width="220"/>
    </td>
    <td align="center">
      <img src="doc/images/yirenzhixia_cn.png" alt="Chinese original" width="220"/>
      <img src="doc/images/yirenzhixia_en.png" alt="English translation" width="220"/>
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Jujutsu Kaisen (JA)</sub></td>
    <td align="center"><sub>Solo Leveling (KR)</sub></td>
    <td align="center"><sub>Yi Ren Zhi Xia (ZH)</sub></td>
  </tr>
</table>

---

## Table of Contents

- [Features](#features)
- [Pipeline Overview](#pipeline-overview)
- [Supported Engines](#supported-engines)
- [Installation](#installation)
- [Desktop App Usage](#desktop-app-usage)
- [Web Server Mode](#web-server-mode)
- [Configuration Reference](#configuration-reference)
- [Story Context & Presets](#story-context--presets)
- [Scene Description Analysis](#scene-description-analysis)
- [Post-Translation Editor](#post-translation-editor)
- [Output Structure](#output-structure)
- [Supported Formats](#supported-formats)
- [Requirements](#requirements)

---

## Features

- **Advanced quality features** — story context injection, page digest, arc summaries, character tracking, translation memory, glossary consistency
- **Full automated pipeline** — detection → OCR → translation → inpainting → rendering, end-to-end
- **Desktop GUI** (PyQt6) with dark/light themes and real-time log panel
- **Built-in editor** — adjust translated text, fonts, colors, and region geometry without re-running the pipeline
- **Per-folder project presets** — assign a different story context and prompt to each manga series in a batch
- **Multiple OCR engines** — local models, PaddleOCR, Manga OCR, and API-based (OpenAI, Gemini, DeepSeek)
- **Multiple translation backends** — OpenAI, Gemini, DeepSeek.
- **Multiple inpainters** — AOT-GAN, LaMa, LaMa-MPE, Stable Diffusion
- **different target languages** supported

---

## Pipeline Overview

Each image is processed through up to nine discrete stages. Every stage can be swapped or disabled independently.

```
Input Image
    │
    ▼
┌──────────────────┐
│ Text Detection   │  DBConvNext / CTD / CRAFT + optional YOLO OBB hybrid
│                  │  → text region quadrilaterals + binary mask
└────────┬─────────┘
         │
    ▼
┌──────────────────┐
│ OCR              │  reads text from each region
│                  │  supports hybrid (primary + secondary engine)
└────────┬─────────┘
         │
    ▼
┌──────────────────┐
│ Scene Analysis   │  (optional) Florence-2 / Moondream2 / JoyCaption / MangaLMM
│                  │  → scene description injected into translation prompt
└────────┬─────────┘
         │
    ▼
┌──────────────────┐
│ Translation      │  OpenAI / Gemini / DeepSeek  …
│                  │  story context · scene context · page digest · character tracking
└────────┬─────────┘
         │
    ▼
┌──────────────────┐
│ Mask Refinement  │  cleans inpainting mask (bubble erosion, edge protection)
└────────┬─────────┘
         │
    ▼
┌──────────────────┐
│ Inpainting       │  removes original text from background
│                  │  AOT-GAN / LaMa / LaMa-MPE / Stable Diffusion
└────────┬─────────┘
         │
    ▼
┌──────────────────┐
│ Text Rendering   │  composites translated text back onto cleaned image
│                  │  auto font size · layout modes · RTL support
└────────┬─────────┘
         │
    ▼
Output Image + JSON metadata
```

## Supported Engines

### Text Detection

| Key | Description |
|-----|-------------|
| `default` / `dbconvnext` | DBConvNext — recommended for manga |
| `ctd` | Comic Text Detector |
| `craft` | CRAFT — general purpose, less suited for manga |
| `none` | Skip detection |

Enable `use_yolo_obb: true` to add a YOLO OBB auxiliary detector in hybrid mode for improved region accuracy.

### OCR

| Key | Type | Notes |
|-----|------|-------|
| `32px` / `48px` / `48px_ctc` | Local | Trained manga OCR models |
| `mocr` | Local | Manga OCR (lazy-loaded) |
| `paddleocr` | Local | General PaddleOCR |
| `paddleocr_korean` / `latin` / `thai` | Local | Language-specific PaddleOCR |
| `paddleocr_vl` / `paddleocr_vl_manga` | Local | PaddleOCR Vision Language Model |
| `openai_ocr` | API | Requires `OPENAI_API_KEY` |
| `gemini_ocr` | API | Requires `GEMINI_API_KEY` |
| `deepseek_ocr` | API | Requires `DEEPSEEK_API_KEY` |

Hybrid OCR: set `use_hybrid_ocr: true` and pick a `secondary_ocr` engine to run a second pass for refinement.

### Translation

| Key | Type | Notes |
|-----|------|-------|
| `openai` / `openai_hq` | API | Requires `OPENAI_API_KEY` |
| `gemini` / `gemini_hq` | API | Requires `GEMINI_API_KEY` |
| `deepseek` / `deepseek_hq` | API | Requires `DEEPSEEK_API_KEY` |
| `original` | — | Keep source text, no translation |
| `none` | — | Strip all text |


### Inpainting

| Key | Description |
|-----|-------------|
| `default` | AOT-GAN |
| `lama_large` | LaMa large model |
| `lama_mpe` | LaMa with multi-phase enhancement |
| `sd` | Stable Diffusion (requires extra dependencies) |
| `original` | No inpainting, keep original pixels |
| `none` | Transparent region (no fill) |

### Upscaling (optional, runs before detection)

| Key | Description |
|-----|-------------|
| `waifu2x` | Anime-optimized upscaler |
| `esrgan` | Enhanced SRGAN |
| `4xultrasharp` | 4x UltraSharp ESRGAN variant |
| `realcugan` | Real-CUGAN |
| `mangajanai` | MangaJaNai — trained specifically for manga |


### Text Rendering

| Key | Description |
|-----|-------------|
| `default` | Qt offscreen renderer (fast, no API calls) |
| `openai_renderer` | AI-driven text placement via OpenAI |
| `gemini_renderer` | AI-driven text placement via Gemini |
| `none` | Skip rendering (inpainted background only) |

---

## Installation (NOT AVAILABLE FOR NOW, SORTING OUT PORTABILITY ISSUES)

### Requirements

- Python 3.10+ (3.12 recommended)
- CUDA-capable GPU recommended (CPU fallback available)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/your-org/comtexia.git
cd comtexia

# 2. Create and activate a virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements_gpu.txt

# 4. Launch the desktop app with GUI
scripts/launch.vbs
```

---

## Desktop App Usage

### Basic Workflow

1. **Add files** — drag and drop images, folders, PDFs, or archives onto the file list, or use the add buttons
2. **Configure** — set your target language, OCR engine, translator, and API keys in the Settings tabs
3. **Translate** — click the **Translate** button; progress is shown in the log panel
4. **Review** — translated images are saved to a `manga_translator_work/result/` subfolder next to the originals
5. **Edit** — open any image in the built-in editor to adjust text, fonts, colors, or region geometry

### Per-Folder Project Presets

When working with multiple manga series simultaneously, each source folder can have its own **Story Context** and **Prompt** file:

1. Right-click a folder node in the file list
2. Select **⚙  Configure Project…**
3. Pick a story context and prompt from the dropdowns
4. The folder node shows a **⚙** prefix when a preset is active

These overrides apply automatically during translation — other folders use the global settings.


## Story Context & Presets

### Story Context (YAML)

Place a `.yaml` file in `resources/story_contexts/` to give the translator narrative background for a series. This is injected into every translation prompt.

```yaml
title: "Bubutsu Kaisen"
genre: action shounen manga
setting: modern Japan, magic and curses

characters:
  - name: Gojo
    role: protagonist
    speech_style: casual, uses slang
  - name: Yuji
    role: cursed energy user
    speech_style: energetic, casual

notes: >
  The series uses a lot of names for abilities called "cursed techniques", be as literal as possible when translating ability names.
```

### Page Digest & Rolling Arc Summary

When translating a multi-page batch, the translator has no memory of what happened on previous pages — each page is a blank slate. The **Page Digest** and **Arc Summary** system gives the LLM a live, accumulating picture of the story.

#### How it works

After each page is translated, an AI call generates a 2–3 sentence structural digest summarising what happened — who appeared, what was said, and what changed. These digests accumulate in a rolling buffer. Before translating the *next* page, the most recent digests (default: last 3) are injected into the system prompt as:

```
RECENT PAGE SUMMARIES (for scene continuity):
Page 1: Gojo and Yuji arrive at an abandoned school. Gojo senses a high-grade cursed spirit and tells Yuji to stay back.
Page 2: Yuji ignores the warning and charges in. He lands a hit but the spirit absorbs the damage and counterattacks.
Page 3: Gojo steps in and neutralises the spirit with his Infinity. He lectures Yuji about recklessness but looks faintly amused.
```

This lets the LLM resolve pronoun references, maintain consistent character voice, and translate callbacks to earlier dialogue correctly.

#### Rolling Arc Summary

Page digests alone solve short-range forgetting (the last few pages), but across 20+ pages even a window of 3 digests loses the premise. The **Arc Summary** compresses the full digest history into a single paragraph of `arc_summary_max_sentences` sentences (default: 5) after each page. The first two digests are always preserved as anchors so the premise is never dropped, even on page 100.

The arc summary is injected above the recent digests:

```
STORY ARC SUMMARY (overall narrative so far):
Yuji Itadori, a first-year student with abnormal physical strength, swallowed a cursed finger
and became a host for the powerful curse Ryomen Sukuna. Gojo Satoru, the strongest sorcerer,
took Yuji under his wing rather than executing him. Together they have been hunting remaining
cursed fingers across Tokyo. Yuji has begun to manifest cursed energy on his own, though Sukuna
occasionally surfaces during moments of extreme danger.
```

#### Configuration

```json
{
  "translator": {
    "page_digest_enabled": true,
    "page_digest_context_size": 3,
    "arc_summary_enabled": true,
    "arc_summary_max_sentences": 5
  }
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `page_digest_enabled` | `false` | Generate a digest after each page |
| `page_digest_context_size` | `3` | How many recent digests to inject per page |
| `arc_summary_enabled` | `false` | Enable rolling arc compression (requires `page_digest_enabled`) |
| `arc_summary_max_sentences` | `5` | Target length of the arc summary paragraph |

> **Note:** Page Digest and Arc Summary make additional API calls (one per page each). Use a fast, cheap model for these if cost is a concern — they do not need to be the same model used for translation.

Debug files are written to `manga_translator_work/debug_digest/` automatically when either feature is active:
- `digests.txt` — all per-page digests in order
- `scenes.txt` — per-page VLM scene descriptions (if Scene Analysis is also enabled)

---

### Other Quality Features

| Feature | Config key | Description |
|---------|-----------|-------------|
| **Character Tracker** | `character_tracker_enabled` | AI-tracks character names, appearances, speech styles, and relationships across pages. Injects a live cast list as context. |
| **Translation Memory** | `translation_memory_enabled` | Caches source → translation pairs. Identical text seen on later pages is reused without a new API call. |
| **Glossary Consistency** | `glossary_consistency_enabled` | Detects proper nouns translated differently across the batch and auto-corrects to the most-used form. |

---

## Scene Description Analysis

Before translation begins, Comtexia can run a Vision Language Model (VLM) over each page to produce a natural-language description of the scene — character actions, expressions, setting, and visual context. This description is injected into the translation system prompt as a **PAGE SCENE CONTEXT** block, giving the LLM grounding it would otherwise lack from text alone.

### How It Works

1. Each page image is passed to the selected VLM backend
2. The model returns a description such as: *"A teenage girl in a school uniform looks surprised, holding a letter. A boy stands in the background by a window."*
3. The description is prepended to the translation prompt under a clearly-labelled context block: `PAGE SCENE CONTEXT — ANALYSIS STAGE USE ONLY`
4. The translator uses this context to disambiguate pronouns, infer emotional tone, and choose appropriate register — without it ever appearing in the output

Enable it in Settings → Translation → **Character/Scene Detection**, and pick a model from the dropdown.

```json
{
  "translator": {
    "character_detection_enabled": true,
    "character_detection_model": "florence-base"
  }
}
```

---

### Available Models

#### Florence-2 (Base)

| Property | Value |
|----------|-------|
| **Key** | `florence-base` |
| **HuggingFace ID** | `microsoft/Florence-2-base` |
| **Download size** | ~460 MB |
| **VRAM** | ~1–2 GB |
| **Speed** | Fast |

Microsoft's Florence-2 base model. Uses the `<MORE_DETAILED_CAPTION>` task with beam search to generate a dense image description. Runs on CPU or GPU. Best choice when speed and low resource use matter more than caption depth.

#### Florence-2 (Large)

| Property | Value |
|----------|-------|
| **Key** | `florence-large` |
| **HuggingFace ID** | `microsoft/Florence-2-large` |
| **Download size** | ~1.5 GB |
| **VRAM** | ~3–4 GB |
| **Speed** | Moderate |

The larger Florence-2 variant. Produces more detailed and nuanced captions than the base model, particularly for complex multi-character scenes. Still much lighter than the LLaVA-family models.

#### Moondream2

| Property | Value |
|----------|-------|
| **Key** | `moondream2` |
| **HuggingFace ID** | `vikhyatk/moondream2` (revision `2025-01-09`) |
| **Download size** | ~1.9 GB |
| **VRAM** | ~2–3 GB |
| **Speed** | Fast |

A compact but capable VQA model. Comtexia prompts it with *"Describe this manga page in detail, including characters, their expressions, actions, and the setting"* via the `answer_question()` API. Well-suited for manga due to its clean understanding of illustrated figures and compositions. Fast enough for large batches.

#### JoyCaption

| Property | Value |
|----------|-------|
| **Key** | `joycaption` |
| **HuggingFace ID** | `fancyfeast/llama-joycaption-beta-one-hf-llava` |
| **Download size** | ~15 GB |
| **VRAM** | ~16 GB (full precision) |
| **Speed** | Slow |
| **Architecture** | `LlavaForConditionalGeneration` (LLaVA) |

JoyCaption Beta One is a high-quality image captioning model built on LLaMA. It uses a system+user chat template: the system prompt establishes a detailed captioning persona, and the user prompt requests a *"very long, very detailed"* description. Produces highly descriptive, natural-language output. Requires a high-VRAM GPU at full precision.

#### JoyCaption (NF4 Quantized)

| Property | Value |
|----------|-------|
| **Key** | `joycaption-nf4` |
| **HuggingFace ID** | `John6666/llama-joycaption-beta-one-hf-llava-nf4` |
| **Download size** | ~4.5 GB |
| **VRAM** | ~6–8 GB |
| **Speed** | Moderate |
| **Quantization** | 4-bit NF4 via `bitsandbytes` |
| **Requires** | CUDA GPU (no CPU fallback) |

The same JoyCaption model loaded in 4-bit NF4 quantization using `BitsAndBytesConfig`. Cuts VRAM from ~16 GB to ~6–8 GB with only a minor quality reduction. The vision tower is kept in `float32` to prevent accuracy loss on the image side. **CUDA is required** — this variant does not run on CPU.

### Model Comparison

| Model | Size | VRAM | Speed | Quality | Best For |
|-------|------|------|-------|---------|----------|
| `florence-base` | 460 MB | ~2 GB | ★★★★★ | ★★★ | Fast batch processing |
| `florence-large` | 1.5 GB | ~4 GB | ★★★★ | ★★★★ | Balanced quality/speed |
| `moondream2` | 1.9 GB | ~3 GB | ★★★★★ | ★★★★ | General use, low VRAM |
| `joycaption` | 15 GB | ~16 GB | ★★ | ★★★★★ | Maximum caption quality |
| `joycaption-nf4` | 4.5 GB | ~7 GB | ★★★ | ★★★★★ | High quality, mid-tier GPU |

---

## Post-Translation Editor

Open any translated image in the editor for non-destructive post-processing:

- **Text editing** — click a region to edit its translated text directly
- **Font & color** — change font family, size, color, stroke per region
- **Geometry** — drag, resize, and rotate text region boxes
- **Layout** — adjust direction (horizontal/vertical), alignment, and line breaks
- **Undo/redo** — full command history (`Ctrl+Z` / `Ctrl+Y`)
- **Export** — save the edited result to the output folder

The editor uses the same renderer as the pipeline, so the preview is pixel-identical to the final output.

---

## Supported Formats

### Input
| Format | Notes |
|--------|-------|
| PNG, JPG, JPEG, WebP, AVIF | Standard images |
| BMP, HEIC, HEIF | Additional image formats |
| PDF | Multi-page, extracted per page |
| EPUB | Comic/manga eBook format |
| CBZ / CBR | Comic archive formats |
| ZIP | General image archive |

### Output
| Format | Notes |
|--------|-------|
| PNG | Lossless (default) |
| JPG / JPEG | Configurable quality |
| WebP | Configurable quality |
| AVIF | Modern compressed format |

---

## Requirements

### Python Packages (key)

| Package | Version | Purpose |
|---------|---------|---------|
| PyQt6 | 6.9.1 | Desktop UI |
| PyTorch | 2.8.0 | ML inference |
| TorchVision | 0.23.0 | Vision models |
| OpenCV | 4.10.0 | Image processing |
| Pillow | 11.3.0 | Image I/O |
| transformers | 4.55.0 | HuggingFace models |
| PaddleOCR | latest | OCR engine |
| FastAPI | 0.116.1 | Web server |
| Pydantic | 2.11.7 | Config validation |
| numpy | ≥2.0, <2.3 | Numerical ops |
| Shapely | 2.1.1 | Geometry operations |
| PyMuPDF | latest | PDF support |

### Hardware

| Setup | Minimum | Recommended |
|-------|---------|-------------|
| RAM | 8 GB | 16 GB+ |
| VRAM | — | 10 GB+ (for local models) |
| GPU | CUDA 12.x GPU |
| Storage | ~10 GB | ~20 GB (models cached) |

Models are downloaded automatically on first use and cached locally.

---
