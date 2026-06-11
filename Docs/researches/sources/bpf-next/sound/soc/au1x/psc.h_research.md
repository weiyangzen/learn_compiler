# Research: sources/bpf-next/sound/soc/au1x/psc.h

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/psc.h`
- Purpose: shared private header for Alchemy PSC audio drivers.
- Important symbols: `struct au1xpsc_audio_data` stores MMIO base, cached config/rate, embedded DAI driver, PM scratch registers, mutex, and DMA IDs; macro helpers derive PSC/I2S/AC97 register offsets from `mmio`.
- Dependencies/integration: included by both controller drivers and some legacy files to reuse the same context layout.
- Risks: the struct mixes generic fields with driver-specific reuse, so unrelated controllers can still depend on it informally, as seen in `ac97c.c`.
- Study notes: the embedded `snd_soc_dai_driver dai_drv` enables per-instance DAI naming in PSC drivers.
