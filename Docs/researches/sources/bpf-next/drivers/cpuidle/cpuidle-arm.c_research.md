# Research: sources/bpf-next/drivers/cpuidle/cpuidle-arm.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-arm.c`
Purpose: generic ARM/ARM64 DT-driven cpuidle driver that provides WFI as state 0 and uses DT `arm,idle-state` nodes plus arch suspend hooks for deeper states. Important symbols: `arm_enter_idle_state()`, `arm_idle_driver`, `arm_idle_state_match[]`, `arm_idle_init_cpu()`, and `arm_cpuidle_init()`. Integration/risk: depends on `dt_init_idle_driver()`, per-CPU driver allocation, and arch-provided suspend backends; if DT has no idle states beyond WFI it deliberately refuses registration. Study note: this is the baseline “simple DT cpuidle” model that PSCI/QCOM variants specialize further.
