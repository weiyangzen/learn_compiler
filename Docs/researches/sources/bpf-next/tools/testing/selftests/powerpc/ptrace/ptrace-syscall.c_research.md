# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-syscall.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-syscall.c`
Purpose: tests `PTRACE_SYSEMU`, `PTRACE_GETREGS`, and `PTRACE_SETREGS` around syscall restart and syscall injection. Important symbols/config: PowerPC field aliases (`user_syscall_nr`, `user_arg*`, `user_ip`), local `PTRACE_SYSEMU` value, and `test_ptrace_syscall_restart()` that rewinds `nip` and swaps `gettid` for `getpid`. Integration role: verifies ptrace syscall-stop semantics on PowerPC, adapted from the x86 test. Risks/study notes: assumes PowerPC `pt_regs` field mapping and 4-byte instruction rewind; any arch ABI change would break it.
