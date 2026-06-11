# Research: sources/bpf-next/sound/soc/fsl/mpc5200_psc_ac97.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/mpc5200_psc_ac97.c`
- Purpose: AC97 CPU DAI driver layered on the MPC5200 PSC DMA core, including AC97 bus read/write/reset operations and analog/digital DAI definitions.
- Important symbols: global `psc_dma`, bus ops `psc_ac97_read()/write()/cold_reset()/warm_reset()`, hw_params helpers for analog/digital slots, `psc_ac97_trigger()`, and `psc_ac97_of_probe()/remove()`.
- Dependencies/integration: depends on `mpc5200_audio_dma_create()`, AC97 core ops registration, MPC52xx PSC AC97 registers, and a static two-DAI component (`.0` analog, `.1` SPDIF/aux).
- Risks/study notes: the file-level static `psc_dma` means only one device is realistically supported. Bus transactions use timeout polling and direct register sequencing; studying reset order is important for hardware bring-up.
