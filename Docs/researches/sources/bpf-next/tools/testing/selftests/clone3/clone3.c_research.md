# Research: sources/bpf-next/tools/testing/selftests/clone3/clone3.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/clone3/clone3.c`
Purpose: table-driven syscall ABI test for `clone3()`, especially argument sizing and `exit_signal` validation. Important symbols: `enum test_mode`, `call_clone3()`, `test_clone3()`, filter helpers `not_root()`/`no_timenamespace()`, and the `tests[]` matrix covering size variants, namespace flags, and invalid signal encodings. Dependencies: `clone3_selftests.h` for `sys_clone3()` and `struct __clone_args`, `kselftest.h`, Linux namespace flags/constants, and root for namespace cases. Integration role: broad sanity/regression coverage for kernel-side argument parsing and size/version compatibility. Risks: `waitpid(-1, ..., __WALL)` in `call_clone3()` waits for any child, which is fine in isolation but assumes no competing children in process context; tests are kernel-version-sensitive because expected errno semantics are ABI assertions. Study notes: the “oversized argument” tests intentionally populate excess bytes to distinguish accepted zero-extended inputs from rejected nonzero tail data.
