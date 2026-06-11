# Research: sources/bpf-next/tools/testing/selftests/syscall_user_dispatch/sud_test.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/syscall_user_dispatch/sud_test.c`
Purpose: functional kselftest harness for syscall user dispatch API semantics and corner cases. Important symbols/config: tests for triggering SIGSYS, bad selector values, bad prctl parameters, selective dispatch/return, disablement, direct-dispatch ranges, and inclusive/exclusive range behavior; helpers `prctl_valid()`, `prctl_invalid()`, `setup_sigsys_handler()`, and `test_range()`. Dependencies/integration: built on `kselftest_harness.h`, `prctl`, `sigaction`, `syscall`, and architecture-specific signal-context manipulation for RISC-V return emulation. Risks/study notes: correctness depends on nuanced kernel ABI details like `si_code`, `si_errno`, and `si_call_addr`; the file intentionally uses bad syscall numbers and selector corruption to validate kernel-side error paths.
