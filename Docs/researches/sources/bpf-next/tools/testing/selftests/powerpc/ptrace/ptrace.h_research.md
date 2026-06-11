# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace.h

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace.h`
Purpose: core helper header implementing userspace ptrace/test utilities for PowerPC selftests. It defines regset note constants (`NT_PPC_*`), lightweight wrappers like `start_trace()`/`stop_trace()`, and many register-specific readers/writers for TAR/PPR/DSCR, TM checkpoint state, FPR/GPR, VMX/VSX, and TM SPRs. Dependencies: Linux ptrace APIs, PowerPC regset ABI, `reg.h`, and `utils.h`; several helpers directly use `PTRACE_GETREGSET`, `PTRACE_SETREGSET`, legacy `GETREGS`, `GETFPREGS`, `GETVSRREGS`, and raw `PTRACE_PEEKUSER`/`POKEUSER`. Integration role: this is the ABI glue layer for the ptrace test subset. Risks/study notes: many helpers allocate memory and never free on success/failure symmetry mistakes (`show_fpr()`, `write_fpr()`, etc. leak), several functions assume caller already attached while others attach/detach internally, and some error messages say `GETREGSET` even on `SETREGSET`, which can confuse triage.
