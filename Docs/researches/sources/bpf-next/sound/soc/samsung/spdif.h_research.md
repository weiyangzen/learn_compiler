# Research: sources/bpf-next/sound/soc/samsung/spdif.h

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/spdif.h`
Purpose: tiny public header defining Samsung SPDIF clock-source selector IDs. Key symbols: `SND_SOC_SPDIF_INT_MCLK`, `SND_SOC_SPDIF_EXT_MCLK`. Dependencies/integration: consumed by controller and machine drivers (`spdif.c`, `smdk_spdif.c`) through `set_sysclk()`. Risks/study notes: effectively an ABI between machine drivers and the SPDIF CPU DAI implementation.
