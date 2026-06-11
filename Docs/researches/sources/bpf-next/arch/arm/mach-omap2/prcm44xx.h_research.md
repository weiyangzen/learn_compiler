# Research: sources/bpf-next/arch/arm/mach-omap2/prcm44xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prcm44xx.h`
- Purpose: declares PRCM partition IDs for OMAP4/OMAP5/DRA7 and exposes the common maximum partition count.
- Important symbols: `OMAP4430_*_PARTITION`, `OMAP54XX_*_PARTITION`, `DRA7XX_*_PARTITION`, `OMAP4_MAX_PRCM_PARTITIONS`.
- Dependencies/integration: `prminst44xx.c` sizes `_prm_bases` from `OMAP4_MAX_PRCM_PARTITIONS` and indexes it with these IDs.
- Risks/study notes: partition numbers are ABI-like internal IDs; bad `.prcm_partition` metadata would redirect register accesses into the wrong base array slot.
