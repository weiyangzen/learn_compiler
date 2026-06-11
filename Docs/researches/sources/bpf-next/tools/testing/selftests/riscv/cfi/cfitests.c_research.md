# Research: sources/bpf-next/tools/testing/selftests/riscv/cfi/cfitests.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/cfitests.c`
Purpose: entrypoint for CFI-related RISC-V tests, focusing on landing-pad/shadow-stack enablement and ptrace visibility of CFI state before delegating to shadow-stack subtests.

Important symbols/configuration: `sigsegv_handler()` distinguishes `SEGV_CPERR` from shadow-stack write faults. `cfi_ptrace_test()` uses `PTRACE_GETREGSET/SETREGSET` with `NT_RISCV_USER_CFI` to validate reported state bits and clear expected-landing-pad state.

Dependencies/integration: depends on `cfi_rv_test.h`, Linux `prctl`/`ptrace` constants, and `execute_shadow_stack_tests()` from `shadowstack.c`. Uses raw `prctl` syscalls rather than libc wrappers.

Risks: several failure paths call `ksft_exit_fail_msg()` and then `exit`, so the test is intentionally hard-fail. The code assumes glibc or loader has already enabled landing pads and shadow stack for the process.

Study notes: the visible test is more about kernel/user ABI reporting than triggering many direct CFI violations.
