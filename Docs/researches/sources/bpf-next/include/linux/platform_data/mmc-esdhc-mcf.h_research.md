# Research: sources/bpf-next/include/linux/platform_data/mmc-esdhc-mcf.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mmc-esdhc-mcf.h`
Purpose: ColdFire eSDHC platform data. Key symbols: `enum cd_types` and `struct mcf_esdhc_platform_data { max_bus_width, cd_type }`. Integration role is minimal card-detect/topology setup. Risks/study: `cd_type` constants encode both “no card-detect” and “permanently wired”, which differ functionally.
