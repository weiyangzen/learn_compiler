# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/kvm_util_arch.h

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/kvm_util_arch.h`
Purpose: arm64-specific extension points for the generic KVM selftest utility layer. Important symbols: empty `struct kvm_mmu_arch` and `struct kvm_vm_arch` fields `has_gic` / `gic_fd`. Dependencies/integration: lets generic `kvm_vm` carry arm64 VGIC state without exposing broader architecture details here. Risks/study notes: extremely small, but `gic_fd` lifecycle correctness depends on external code since no ownership helpers are defined in this header.
