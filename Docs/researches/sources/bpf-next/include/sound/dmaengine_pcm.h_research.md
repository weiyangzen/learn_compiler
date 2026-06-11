# Research: sources/bpf-next/include/sound/dmaengine_pcm.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/dmaengine_pcm.h`
- Purpose: generic ALSA DMAEngine PCM helper API and configuration types.
- Important symbols/configuration: inline `snd_pcm_substream_to_dma_direction()`; helper prototypes for hwparams translation, trigger, pointer, open/close, and channel request; `struct snd_dmaengine_dai_dma_data`; `struct snd_dmaengine_pcm_config`; driver flags such as `SND_DMAENGINE_PCM_DAI_FLAG_PACK`, `SND_DMAENGINE_PCM_FLAG_COMPAT`, `SND_DMAENGINE_PCM_FLAG_NO_DT`, `SND_DMAENGINE_PCM_FLAG_HALF_DUPLEX`; wrapper struct `dmaengine_pcm`.
- Dependencies: ALSA PCM/SoC and DMAEngine headers.
- Integration role: shared infrastructure for SoC DAIs that stream through DMAEngine instead of bespoke PCM backends.
- Risks: `SND_DMAENGINE_PCM_DAI_FLAG_PACK` deliberately shifts format validation burden onto the DAI driver. Compat-vs-devicetree channel discovery is configuration-sensitive. Half-duplex mode shares a channel between playback and capture and needs careful serialization.
- Study notes: understand `snd_dmaengine_dai_dma_data` first, then how `snd_dmaengine_pcm_config` chooses channel-discovery and slave-config preparation.
