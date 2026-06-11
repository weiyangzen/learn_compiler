# Research: sources/bpf-next/drivers/cpuidle/cpuidle-qcom-spm.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-qcom-spm.c`
Purpose: Qualcomm cpuidle driver using SAW/SPM hardware plus SCM firmware to enter SPC-based low-power states described in DT. Important symbols: `cpuidle_qcom_spm_data`, `qcom_pm_collapse()`, `qcom_cpu_spc()`, `spm_enter_idle_state()`, `qcom_spm_idle_driver`, and `spm_cpuidle_register()`. Integration/risk: depends on per-CPU `qcom,saw` phandles, SPM driver data from another device, SCM availability, and DT idle-state parsing; it explicitly resets SPM mode back to standby after suspend to avoid accidental later powerdown. Study note: this file combines DT cpuidle parsing with a vendor-specific hardware/firmware suspend sequence, making it a good comparison point against the generic ARM and PSCI drivers.
