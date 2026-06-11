# Research: sources/bpf-next/drivers/firmware/psci/psci.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/psci/psci.c`
- Purpose: core Arm PSCI firmware glue for CPU power, suspend, restart/poweroff, DT/ACPI discovery, and optional SMCCC/hibernate/debugfs integration.
- Important symbols: global `psci_ops`, `invoke_psci_fn`, `psci_conduit`, `resident_cpu`; version-specific wrappers like `psci_0_1_*`, `psci_0_2_*`; feature flags `psci_cpu_suspend_feature`, `psci_system_reset2_supported`, `psci_system_off2_hibernate_supported`.
- Configuration/probing: `psci_dt_init()` matches `arm,psci*` compatibles and chooses `psci_0_1_init`, `psci_0_2_init`, or `psci_1_0_init`; `psci_acpi_init()` forces PSCI 0.2+ for ACPI. Conduit comes from DT `"method"` or ACPI helpers.
- Dependencies/integration: uses SMCCC (`arm_smccc_smc/hvc`), suspend/cpuidle, restart/poweroff hooks, KVM hypervisor feature init via `kvm_init_hyp_services()`, and platform suspend ops.
- Risks: many paths trust firmware return values and capabilities; resident Trusted OS handling is critical because bad `CPU_OFF` on the TOS CPU is treated as fatal; version/conduit mismatch or bad DT properties abort initialization.
- Study notes: good entry points are `psci_probe()`, `psci_0_2_set_functions()`, and the suspend path split between `psci_cpu_suspend_enter()` and `psci_system_suspend_enter()`.
