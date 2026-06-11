# Research: sources/bpf-next/tools/testing/selftests/riscv/abi/pointer_masking.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/abi/pointer_masking.c`
Purpose: validates RISC-V pointer masking (`PMLEN`) and tagged-address ABI behavior across prctl, dereference semantics, fork/exec inheritance, and sysctl enable/disable.

Important symbols/configuration: local fallbacks for `PR_PMLEN_SHIFT/MASK`; globals `min_pmlen` and `max_pmlen`; test groups in `tests[]` drive the plan count. Signal handling uses `sigsetjmp`/`siglongjmp` to classify SIGSEGV outcomes.

Dependencies/integration: depends on RISC-V tagged-address prctls, `/proc/sys/abi/tagged_addr_disabled`, `/dev/zero`, and a pipe for kernel pointer dereference tests. Emits all results through `kselftest.h`.

Risks: bit arithmetic like `1UL << (__riscv_xlen - pmlen - 1)` assumes valid shift ranges; the selected PMLEN values are constrained to avoid that. `execve("/proc/self/exe", ...)` relies on self-exec behavior and `argv[0][0]` sentinel logic.

Study notes: the distinction between “pointer can be dereferenced in userspace” and “kernel syscalls accept tagged user pointers” is central; the file tests both separately.
