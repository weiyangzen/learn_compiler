# Research: sources/bpf-next/arch/arm/mach-tegra/reset.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/reset.h`
- Purpose: shared constants/macros for reset-handler data layout and IRAM-based state access.
- Important symbols: `TEGRA_RESET_*` indices, `RESET_DATA(x)`, `tegra_cpu_lp1_mask`, `tegra_cpu_lp2_mask`, handler offset/size macros, and `tegra_cpu_reset_handler_init()`.
- Dependencies/integration: consumed by both C and assembly reset/PM code.
- Risks/study notes: the LP1/LP2 mask macros depend on link-time symbol arithmetic and the handler being copied unchanged into IRAM.
