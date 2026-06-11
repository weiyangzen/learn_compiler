# Research: sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/ucall.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/ucall.h`
- Purpose: LoongArch ucall transport identical in shape to arm64: `UCALL_EXIT_REASON = KVM_EXIT_MMIO` and `ucall_arch_do_ucall()` stores the ucall pointer through `ucall_exit_mmio_addr`.
- Dependencies/integration: plugs LoongArch into the common ucall framework via `kvm_util.h`. Risk/study: same per-VM duplicated-global caveat as arm64 applies.
