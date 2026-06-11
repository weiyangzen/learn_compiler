# Research: sources/bpf-next/drivers/cpuidle/cpuidle-exynos.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-exynos.c`
Purpose: Exynos cpuidle driver with either a simple AFTR low-power state or a coupled SMP powerdown sequence for specific SoCs. Important symbols: `exynos_idle_barrier`, `exynos_cpuidle_pdata`, `exynos_enter_coupled_lowpower()`, `exynos_enter_lowpower()`, and the two driver variants `exynos_idle_driver` / `exynos_coupled_idle_driver`. Integration/risk: for Exynos4210/3250 SMP it relies on platform callbacks plus `cpuidle_coupled_parallel_barrier()`; otherwise it falls back to CPU0-only AFTR entry, so SoC/mode detection controls correctness. Study note: unlike `coupled.c`, the cross-CPU sequencing inside the actual low-power state is platform-specific here.
