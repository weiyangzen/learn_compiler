# Research: sources/bpf-next/sound/soc/fsl/mpc5200_dma.h

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/mpc5200_dma.h`
- Purpose: private header defining MPC5200 PSC DMA stream/device state and helper prototypes.
- Important symbols: `struct psc_dma_stream`, `struct psc_dma`, `to_psc_dma_stream()`, and create/destroy declarations.
- Dependencies/integration: shared by the MPC5200 DMA core and PSC AC97/I2S front-ends.
- Risks/study notes: stream state includes both PCM runtime bookkeeping and AC97 slot state, reflecting the shared DMA core design.
