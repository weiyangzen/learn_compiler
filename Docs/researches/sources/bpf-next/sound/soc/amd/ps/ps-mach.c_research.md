# Research: sources/bpf-next/sound/soc/amd/ps/ps-mach.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/ps/ps-mach.c`
- Purpose: minimal ALSA machine driver for Pink Sardine DMIC-only configurations.
- Important symbols/config: single DAI link `acp63_dai_pdm[]`, card `acp63_card`, CPU/platform component `"acp_ps_pdm_dma.0"`, codec `"dmic-codec.0"`/`"dmic-hifi"`, probe `acp63_probe()`.
- Dependencies/integration: registered only when the PCI driver decides PDM is present without SoundWire; depends on the PDM DMA platform device and generic `dmic-codec`.
- Risks/study notes: `struct acp63_pdm *machine = NULL;` is stored as card drvdata but unused here; this file is intentionally thin, so most behavior lives in the DMA driver and generic codec.
