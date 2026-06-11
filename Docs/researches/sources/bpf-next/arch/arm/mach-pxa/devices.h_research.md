# Research: sources/bpf-next/arch/arm/mach-pxa/devices.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/devices.h`
Purpose: declarations for platform devices and registration helpers exported by `devices.c` and companion SoC files. Key symbols/config: `PDMA_FILTER_PARAM()` helper for DMA slave maps; externs for family-specific device objects and helper functions such as `pxa_register_device()` and `pxa2xx_set_dmac_info()`. Dependencies/integration: included by board/SoC files to register or reference shared device instances. Risks/study notes: many externs are defined outside this prompt subset, so this header is also a map of expected cross-file linkage.
