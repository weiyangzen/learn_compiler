# Research: sources/bpf-next/tools/testing/selftests/clone3/clone3_selftests.h

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/clone3/clone3_selftests.h`
Purpose: shared clone3 syscall shim and support definitions for this directory. Important symbols: local `struct __clone_args`, `ptr_to_u64()`, fallback `__NR_clone3`, `sys_clone3()`, and `test_clone3_supported()`. Dependencies: direct `syscall()`, Linux clone flags/types, `kselftest.h`. Integration role: normalizes clone3 access even if libc lacks wrappers and provides a common probe that skips tests on `ENOSYS` while rejecting kernels that wrongly accept invalid `exit_signal`. Risks: locally duplicated struct layout must stay aligned with kernel UAPI; the support probe spawns a child on unexpected success and treats that as fatal. Study notes: `test_clone3_supported()` intentionally uses an always-invalid `exit_signal = -1` to distinguish syscall presence from semantic acceptance.
