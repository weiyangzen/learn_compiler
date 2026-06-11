# Research: sources/bpf-next/sound/ppc/snd_ps3.h

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/snd_ps3.h`
- Purpose: private definitions for the PS3 ALSA driver.
- Important symbols: `enum snd_ps3_dma_filltype`, `enum snd_ps3_ch`, `struct snd_ps3_avsetting_info`, `struct snd_ps3_card_info`, plus FIFO/DMA sizing constants.
- Dependencies: Linux IRQ types and PS3 system bus types referenced by the struct fields.
- Integration role: shared state definition for `snd_ps3.c`, describing MMIO mapping, IRQ, AV settings, DMA ring tracking, null buffer, and runtime flags.
- Risks: DMA bookkeeping stores raw pointers for both channels and assumes the ALSA buffer is split evenly into left/right halves.
- Study notes: `SND_PS3_PCM_PREALLOC_SIZE` and `SND_PS3_DMA_REGION_SIZE` derive directly from DMAC block limits and the extra null buffer requirement.
