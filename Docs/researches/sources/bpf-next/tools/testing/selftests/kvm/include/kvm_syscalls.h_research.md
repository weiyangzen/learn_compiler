# Research: sources/bpf-next/tools/testing/selftests/kvm/include/kvm_syscalls.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/kvm_syscalls.h`
- Purpose: macro layer that declares raw syscall shims plus “assert-success” wrappers (`kvm_<name>()`), mainly for syscalls not provided by linked libraries or with custom selftest error handling.
- Dependencies/integration: uses `syscall(2)`, `TEST_ASSERT`, and argument-mapping macros (`DECLARE_ARGS`, `UNPACK_ARGS`) to generate uniform wrappers; also provides special handling for `mmap()` and `dup()`.
- Risks/study: `__KVM_SYSCALL_DEFINE()` assumes success is `0`, so it is only correct for syscalls with that convention; wrappers returning nonzero success values need bespoke helpers like `kvm_mmap()`/`kvm_dup()`.
