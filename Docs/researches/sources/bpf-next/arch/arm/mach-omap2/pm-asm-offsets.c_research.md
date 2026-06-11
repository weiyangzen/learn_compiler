# Research: sources/bpf-next/arch/arm/mach-omap2/pm-asm-offsets.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/pm-asm-offsets.c`
Purpose: build-time generator for assembly offsets used by AM33xx/AM43xx PM SRAM code. Important symbols are the `DEFINE()` calls for fields in `struct am33xx_pm_sram_data` and `struct am33xx_pm_ro_sram_data`, plus `ti_emif_asm_offsets()`. Dependencies are `linux/kbuild.h`, `pm33xx` platform data, and TI EMIF SRAM helpers; integration role is ABI glue between C struct layouts and hand-written assembly. Risk/study note: any struct layout change must be accompanied by rebuild/regeneration; this file is pure build tooling, not runtime PM logic.
