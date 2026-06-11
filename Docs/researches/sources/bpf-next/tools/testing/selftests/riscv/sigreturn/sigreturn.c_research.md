# Research: sources/bpf-next/tools/testing/selftests/riscv/sigreturn/sigreturn.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/sigreturn/sigreturn.c`
Purpose: validates that RISC-V vector state is restored across signal delivery, including modifications made by the signal handler itself.

Important symbols/configuration: `RISCV_V_MAGIC`, `DEFAULT_VALUE`, `SIGNAL_HANDLER_OVERRIDE`. `vector_sigreturn()` loads a vector register, intentionally faults, lets the handler advance PC, and then reads the vector register back.

Dependencies/integration: depends on `ucontext_t` layout with vector extension state, `<linux/ptrace.h>` definitions, and kselftest harness macros.

Risks: the handler walks extra extension state by assuming `__fpregs` is followed by a `__riscv_extra_ext_header` and then vector state. This is ABI-sensitive and kernel/libc-structure sensitive.

Study notes: the second test is the key one: it proves handler-written vector data survives `sigreturn`.
