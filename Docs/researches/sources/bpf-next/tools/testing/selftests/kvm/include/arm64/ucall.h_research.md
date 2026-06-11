# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/ucall.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/ucall.h`
- Purpose: arm64 ucall transport definition using `KVM_EXIT_MMIO`; guest ucalls write a guest virtual address into per-VM `ucall_exit_mmio_addr`.
- Dependencies/integration: depends on `kvm_util.h` for `gva_t` and `WRITE_ONCE`; paired with common ucall logic in `ucall_common.h`. Risk/study: the comment matters operationally, since `ucall_exit_mmio_addr` is duplicated guest global state and must not be read from host memory directly.
