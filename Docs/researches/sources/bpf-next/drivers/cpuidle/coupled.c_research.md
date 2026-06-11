# Research: sources/bpf-next/drivers/cpuidle/coupled.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/coupled.c`
Purpose: generic helper layer for “coupled” idle states where multiple CPUs must enter a shared low-power state together. Important symbols: `struct cpuidle_coupled`, the combined `ready_waiting_counts` protocol, poke machinery (`cpuidle_coupled_poke*`), `cpuidle_enter_state_coupled()`, registration helpers, and CPU hotplug prevention hooks. Integration/risk: consumed by coupled-capable drivers via `CPUIDLE_FLAG_COUPLED`, `safe_state_index`, and `dev->coupled_cpus`; correctness depends on subtle atomic/barrier ordering and online-mask stabilization, so races are the primary study risk. Study note: this file is the concurrency core of coupled cpuidle and is worth reading alongside a user like `cpuidle-cps.c` or Exynos.
