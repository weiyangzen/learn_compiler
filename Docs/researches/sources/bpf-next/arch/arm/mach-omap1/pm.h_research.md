# Research: sources/bpf-next/arch/arm/mach-omap1/pm.h

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/pm.h`
Purpose: shared PM constants, save/restore macros, assembler-visible offsets, and suspend symbol declarations. Important symbols: `CLKGEN_REG_ASM_BASE`, sleep request constants, `ARM_SAVE/DSP_SAVE/ULPD_SAVE/...`, save-state enums, `omap1510_cpu_suspend()`, `omap1610_cpu_suspend()`. Dependencies/integration: consumed by both C PM code and `sleep.S`, so it defines cross-language ABI. Risks/study notes: enum ordering sizes the save arrays in `pm.c`; any mismatch between macros, arrays, and assembly assumptions is critical.
