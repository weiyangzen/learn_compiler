# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/kvm_util_arch.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/kvm_util_arch.h`
- Purpose: x86-specific extension of generic VM/MMU state via `pte_masks`, `kvm_mmu_arch`, `kvm_vm_arch`, protected-memory detection, and `vcpu_arch_put_guest()` forced-emulation write logic.
- Dependencies/integration: imported by `kvm_util.h`; generic page-table helpers consume the mask fields, and guest write paths optionally exercise emulation via `KVM_FEP`.
- Risks/study: `vcpu_arch_put_guest()` deliberately injects randomness and alternate instruction forms, so test determinism depends on `is_forced_emulation_enabled` and `guest_rng`.
