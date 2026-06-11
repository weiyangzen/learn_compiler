# Research: sources/bpf-next/drivers/cpuidle/cpuidle-calxeda.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-calxeda.c`
Purpose: Calxeda ARM cpuidle driver with WFI and a PSCI-based power-gated state. Important symbols: `CALXEDA_IDLE_PARAM`, `calxeda_idle_finish()`, `calxeda_pwrdown_idle()`, and `calxeda_idle_driver`. Integration/risk: relies on `psci_ops.cpu_suspend` and `cpu_suspend()` using `cpu_resume` physical address; it is simple but assumes PSCI suspend semantics are stable. Study note: a compact example of a non-DT cpuidle driver using PSCI directly instead of the generic PSCI cpuidle framework.
