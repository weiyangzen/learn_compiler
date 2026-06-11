# Research: sources/bpf-next/arch/arm/mach-tegra/pm.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/pm.c`
- Purpose: main Tegra suspend implementation covering LP2 CPU suspend and LP1 system suspend, plus suspend-mode validation and IRAM staging.
- Important symbols: global PM state (`tegra_lp1_iram`, `tegra_tear_down_cpu`, `tegra_sleep_core_finish`, `tegra_sleep_func`); `tegra_pm_enter_lp2()`; `tegra_suspend_enter()`; `tegra_pm_init_suspend()` selects mode-specific hooks and registers `platform_suspend_ops`.
- Dependencies/integration: depends on trusted-foundations firmware hooks, outer-cache operations, flow-controller/PMC helpers, low-level assembly finish functions, and IRAM mappings.
- Risks/study notes: extensive global mutable state and SoC/runtime dispatch; many paths assume CPU0 execution and may `BUG()` on impossible conditions; LP1 support is downgraded to LP2 if IRAM resources cannot be prepared.
