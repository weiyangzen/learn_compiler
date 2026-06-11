# Research: sources/bpf-next/tools/testing/selftests/x86/ptrace_syscall.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/ptrace_syscall.c`
Purpose: x86 selftest for syscall register preservation and ptrace-driven syscall restart behavior across `int $0x80`, `PTRACE_SYSEMU`, and `PTRACE_SYSCALL`. Important symbols: bitness-agnostic `user_*` register aliases, `struct syscall_args32`, `do_full_int80()`, `test_sys32_regs()`, `test_ptrace_syscall_restart()`, `test_restart_under_ptrace()`. Dependencies/integration: uses `helpers.h` signal helpers, `raw_syscall_helper_32.S` on `__i386__`, and Linux ptrace/user-reg ABI (`struct user_regs_struct`, `orig_rax/orig_eax`, `SYS_*`). Risks/study notes: relies on precise IP rewinding (`user_ip -= 2`) and architecture-specific syscall-entry semantics; tests kernel restart correctness for modified regs and ignored-signal `pause()` restart, so failures usually indicate ABI or ptrace stop/regset bugs rather than libc issues.
