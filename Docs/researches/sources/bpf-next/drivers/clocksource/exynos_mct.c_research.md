# Research: sources/bpf-next/drivers/clocksource/exynos_mct.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/exynos_mct.c`
- Purpose/integration: Samsung Exynos multi-core timer driver. It provides a global free-running clocksource, an optional global comparator clockevent, and local per-CPU clockevents, with DT-driven local-timer IRQ mapping.
- Key points/risks/study notes: important symbols are `exynos4_mct_write()` for posted-write synchronization, `mct_frc`, `mct_comp_device`, `percpu_mct_tick`, and `mct_init_dt()`. The code is highly initialization-sensitive and uses `panic()` on some hardware failures, so timing/IRQ bring-up correctness is assumed rather than gracefully recovered.
