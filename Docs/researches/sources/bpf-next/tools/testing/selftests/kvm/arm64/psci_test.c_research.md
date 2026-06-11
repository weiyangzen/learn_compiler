# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/psci_test.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/psci_test.c`
- Purpose: tests KVM’s PSCI implementation for `CPU_ON`, `SYSTEM_SUSPEND`, and `SYSTEM_OFF2`.
- Important symbols: PSCI wrapper helpers (`psci_cpu_on`, `psci_affinity_info`, `psci_system_suspend`, `psci_system_off2`, `psci_features`), `setup_vm()`, `assert_vcpu_reset()`, and separate host/guest test pairs.
- Dependencies/integration: creates two PSCI-enabled vCPUs with `KVM_ARM_VCPU_PSCI_0_2`; uses `KVM_EXIT_SYSTEM_EVENT`, `KVM_CAP_ARM_SYSTEM_SUSPEND`, MP-state control, and PSCI version register reads.
- Integration role: validates both guest-returned PSCI values and host-observed KVM exits/side effects, especially reset state after `CPU_ON` and shutdown/suspend event metadata.
- Risks: `SYSTEM_OFF2` test depends on PSCI v1.3 exposure and on KVM translating a normally terminal call into resumable shutdown events for testing.
- Study notes: `host_test_system_off2()` explicitly restarts the vCPU after each shutdown event, which is central to covering both alias forms of hibernate-off.
