# Research: sources/bpf-next/arch/arm64/kvm/psci.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/psci.c`
Purpose: PSCI emulation for arm64 guests across PSCI 0.1, 0.2, and 1.x, including CPU power control and system-event exits.

Important symbols/configuration:
- CPU control: `kvm_psci_vcpu_suspend()`, `kvm_psci_vcpu_on()`, `kvm_psci_vcpu_affinity_info()`.
- System events: `kvm_prepare_system_event()`, `kvm_psci_system_off/reset/off2/reset2/system_suspend()`.
- Versioned dispatch: `kvm_psci_0_1_call()`, `kvm_psci_0_2_call()`, `kvm_psci_1_x_call()`, `kvm_psci_call()`.
- Compatibility helpers: `kvm_psci_narrow_to_32bit()`, `kvm_psci_check_allowed_function()`.

Dependencies/integration:
- Uses SMCCC helpers for argument/result marshalling.
- Integrates with vCPU reset requests, MP state transitions, and `KVM_EXIT_SYSTEM_EVENT` userspace exits.

Risks:
- `CPU_ON` ordering is sensitive: reset state must become visible before `RUNNABLE`.
- `SYSTEM_OFF`/`RESET` paths intentionally preload `INTERNAL_FAILURE` if userspace wrongly resumes the VM.
- 32-bit narrowing mutates argument registers in place for mixed-width PSCI calls.

Study notes:
- The most important split is “returns to guest” vs “exits to userspace”.
- PSCI feature advertisement in 1.x is explicit and easy to audit.
