# Research: sources/bpf-next/include/linux/platform_data/pm33xx.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/pm33xx.h`
Purpose: AM33xx/43xx PM platform-data and SRAM-interface definitions. Key symbols: `WFI_FLAG_*`, `struct am33xx_pm_sram_addr`, `am33xx_pm_platform_data`, packed/aligned SRAM data structs. Depends on `kbuild.h`/`types.h`; integration role is a contract between C PM code and SRAM/assembly suspend paths. Risks/study: packed/aligned layouts are ABI-critical with assembly (`sleep33xx.S`/`sleep43xx.S` per comments); function-pointer callbacks coordinate the entire suspend flow.
