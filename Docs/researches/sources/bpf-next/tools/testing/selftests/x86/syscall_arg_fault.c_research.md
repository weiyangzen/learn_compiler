# Research: sources/bpf-next/tools/testing/selftests/x86/syscall_arg_fault.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/syscall_arg_fault.c`
Purpose: tests fault handling for 32-bit fast-syscall argument fetch when stack-based arguments are unreadable, including TF-assisted variants and known KVM non-progress bugs. Important symbols: `sigsegv_or_sigbus()`, `sigtrap()`, `sigill()`, `sigtrap_consecutive_syscalls`, invalid-state inline asm for `sysenter`/`syscall`. Dependencies/integration: uses `helpers.h`, altstack, EFLAGS TF manipulation, and x86 register-level knowledge that 32-bit fast syscall ABIs spill one argument via user stack. Risks/study notes: success accepts `-EFAULT` or `-ENOSYS` in AX; test also treats repeated traps on `SYSCALL/SYSENTER` as a warning for virtualization bugs rather than hard failure.
