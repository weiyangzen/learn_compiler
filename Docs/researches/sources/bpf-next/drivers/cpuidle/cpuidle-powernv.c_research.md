# Research: sources/bpf-next/drivers/cpuidle/cpuidle-powernv.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-powernv.c`
Purpose: PowerNV cpuidle driver that builds cpuidle states dynamically from firmware-advertised OPAL idle states, with snooze/nap/fastsleep/stop variants and CPU hotplug integration. Important symbols: `powernv_states[]`, `stop_psscr_table[]`, `get_snooze_timeout()`, `snooze_loop()`, `stop_loop()`, `powernv_add_idle_states()`, and `powernv_processor_idle_init()`. Integration/risk: depends heavily on platform firmware state descriptors (`pnv_idle_states`, `pnv_get_supported_cpuidle_states()`), timer-stop semantics, and PSSCR values; incorrect firmware data or latency filtering can hide or mischaracterize states. Study note: this is one of the most dynamic cpuidle drivers here, with runtime state synthesis rather than static tables.
