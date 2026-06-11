# Research: sources/bpf-next/drivers/cpuidle/cpuidle-big_little.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-big_little.c`
Purpose: ARM big.LITTLE cpuidle driver using MCPM and DT idle-state parsing to register separate cpuidle drivers for A7 and A15 clusters. Important symbols: `bl_enter_powerdown()`, `bl_powerdown_finisher()`, `bl_idle_little_driver`, `bl_idle_big_driver`, and `bl_idle_driver_init()`. Integration/risk: requires machine compatibility plus `mcpm_is_available()`, maps CPUs to drivers by `smp_cpuid_part()`, and documents that governor semantics do not model cluster states cleanly, so latency/residency tuning is approximate. Study note: this file shows one approach to per-cluster cpuidle without the generic coupled helper.
