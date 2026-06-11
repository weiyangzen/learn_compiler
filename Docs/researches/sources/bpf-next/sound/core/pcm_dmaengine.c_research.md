# Research: sources/bpf-next/sound/core/pcm_dmaengine.c

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/pcm_dmaengine.c`
- Purpose: reusable helper layer for DMAengine-backed ALSA PCM drivers, covering channel setup, slave-config derivation, trigger/pointer helpers, and runtime hw-param refinement from DMA capabilities.
- Important symbols/configuration: runtime private state `struct dmaengine_pcm_runtime_data`; exported helpers `snd_hwparams_to_dma_slave_config()`, `snd_dmaengine_pcm_set_config_from_dai_data()`, `snd_dmaengine_pcm_trigger()`, `snd_dmaengine_pcm_pointer()`, `snd_dmaengine_pcm_open()/close()`, `snd_dmaengine_pcm_refine_runtime_hwparams()`.
- Dependencies: Linux DMAengine API, ASoC DMA data (`struct snd_dmaengine_dai_dma_data`), and ALSA PCM runtime/hw-constraint helpers.
- Integration role: bridges generic ALSA PCM callbacks and DMAengine cyclic transfers. Drivers can use it to avoid duplicating common trigger/pointer/open/close code and to constrain supported sample formats based on DMA bus-width capability.
- Risks: pointer accuracy depends on DMA residue reporting; the deprecated `pointer_no_residue` shows why. Pause/resume behavior depends on DMA capabilities. Format refinement assumes physical widths map cleanly to DMA bus widths, and packed DAI mode intentionally skips format restriction.
- Study notes: `dmaengine_pcm_prepare_and_submit()` is the core start path; `snd_dmaengine_pcm_refine_runtime_hwparams()` is important when debugging “format advertised but DMA corrupts it” issues.
