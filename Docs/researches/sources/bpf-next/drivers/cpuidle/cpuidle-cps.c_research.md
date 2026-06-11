# Research: sources/bpf-next/drivers/cpuidle/cpuidle-cps.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-cps.c`
Purpose: MIPS CPS cpuidle driver supporting coherent wait, non-coherent wait, clock-gated, and power-gated states, optionally as coupled states. Important symbols: `enum cps_idle_state`, `cps_nc_enter()`, `cps_driver`, and `cps_cpuidle_init()`; it queries `cps_pm_support_state()` and `coupled_coherence`. Integration/risk: registers one device per possible CPU and conditionally sets `CPUIDLE_FLAG_COUPLED` on deeper states, so it directly consumes the generic coupled framework when required. Study note: this is a good consumer example for `coupled.c` because the coupling decision is purely capability-driven.
