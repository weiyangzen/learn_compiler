# Research: sources/bpf-next/sound/soc/renesas/dma-sh7760.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/renesas/dma-sh7760.c`
- Purpose: PCM platform driver for SH7760 DMABRG audio DMA, handling two fixed hardware units with half/full-buffer IRQ driven period updates.
- Key symbols: `struct camelot_pcm` stores MMIO base, IRQ IDs, active substreams, period sizes/state; `camelot_pcm_hardware` forces exactly two periods with large minimum period size.
- Integration: component callbacks implement open/close/hw_params/prepare/trigger/pointer/pcm_new; hardware is indexed by CPU DAI id into `cam_pcm_data[]`.
- Dependencies: SH `dmabrg` API, direct MMIO register programming, ALSA PCM managed continuous buffer allocation.
- Risks / study notes: hard-coded physical MMIO addresses and direct `runtime->dma_area` programming assume platform-specific mappings; capture/playback `recv` naming is inverted/confusing; pointer reporting is coarse and just flips between period 0 and 1.
