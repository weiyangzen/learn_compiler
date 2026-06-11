# Research: sources/bpf-next/include/kvm/arm_psci.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kvm/arm_psci.h`
- Purpose: ARM PSCI virtualization helpers for KVM.
- Important symbols/configuration: version constants up to `KVM_ARM_PSCI_1_3`; `kvm_psci_version()` returns `0.1` when the VCPU lacks PSCI 0.2 support, otherwise returns a userspace-overridden `kvm->arch.psci_version` or the latest supported version; `kvm_psci_call()` is the PSCI dispatcher.
- Dependencies/integration: depends on KVM feature bit `KVM_ARM_VCPU_PSCI_0_2`, `struct kvm_vcpu`, and UAPI PSCI version macros.
- Risks: version reporting is policy-heavy: from 0.2 onward it intentionally advertises the latest unless userspace constrained it, so behavior is not a simple reflection of internal implementation revision.
- Study notes: the comment makes clear ABI compatibility is treated as cumulative across PSCI revisions.
