# Research: sources/bpf-next/arch/sh/boards/mach-hp6xx/pm.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-hp6xx/pm.c`
Purpose: suspend-to-RAM path for HP6x0, including low-level watchdog, PLL, self-refresh, and HD64461 state handling. Important symbols: `pm_enter()` performs VBR relocation to a temporary wakeup handler page, enters self-refresh and `cpu_sleep()`, then restores clocks and standby state; `hp6x0_pm_enter()` wraps board-specific peripheral quiesce/restore and registers `hp6x0_pm_ops` at `late_initcall`. Dependencies/integration: SH watchdog, frequency control, DAC, HD64461 companion chip, wakeup stub symbols from `pm_wakeup.S`, and generic suspend core. Risks/study: this is fragile resume machinery with handwritten clock ordering and temporary exception-vector replacement; failures here are likely catastrophic and hard to debug.
