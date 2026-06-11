# Research: sources/bpf-next/include/linux/platform_data/ti-prm.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/ti-prm.h`
Purpose: TI PRM platform data for clockdomain control. Key symbols: `struct ti_prm_platform_data` with deny/allow idle callbacks and `clkdm_lookup`. Integration role is bridging PRM logic to clockdomain framework helpers. Risks/study: the API is small but sits on power-management critical paths.
