# Research: sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/kvm_util_arch.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/kvm_util_arch.h`
- Purpose: placeholder LoongArch arch-extension types, defining empty `kvm_mmu_arch` and `kvm_vm_arch`.
- Dependencies/integration: satisfies the generic `kvm_util.h` arch hook contract without adding extra per-arch state. Risk/study: its emptiness means LoongArch-specific VM/MMU state must live elsewhere or is not yet modeled here.
