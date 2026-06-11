# Research: sources/bpf-next/sound/soc/stm/Makefile

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/stm/Makefile`
- Purpose: build map for STM32 sound drivers.
- Dependencies/integration: SAI builds as parent plus sub-block objects, I2S and SPDIFRX each have one object, and DFSDM capture is `stm32_adfsdm.o`.
- Risks/study notes: the visible file set shows `stm32_sai.c` is only the parent/container; functional per-block behavior is partly elsewhere.
