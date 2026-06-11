# Research: sources/bpf-next/arch/arm/mach-omap2/sleep33xx.S

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sleep33xx.S`
- Purpose: AM33xx SRAM suspend/resume code handling cache maintenance, EMIF self-refresh/context save, optional WKUP_M3 wake registration, and deep-sleep resume.
- Important symbols: `am33xx_do_wfi`, `am33xx_resume_from_deep_sleep`, `am33xx_pm_sram`, `am33xx_pm_ro_sram_data`, and flag-driven branches using `WFI_FLAG_*`.
- Dependencies/integration: consumes SRAM-resident EMIF function table offsets from `<linux/ti-emif-sram.h>`, PM data layout offsets from `pm-asm-offsets.h`, and CM clockctrl constants.
- Risks/study notes: logic depends heavily on `wfi_flags`; wrong flag combinations could skip required cache or EMIF steps. Resume address is computed as `cpu_resume - PAGE_OFFSET + 0x80000000`, so physical/virtual mapping assumptions are baked in.
