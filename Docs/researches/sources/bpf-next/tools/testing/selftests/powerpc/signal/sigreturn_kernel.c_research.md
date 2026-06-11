# Research: sources/bpf-next/tools/testing/selftests/powerpc/signal/sigreturn_kernel.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/signal/sigreturn_kernel.c`
Purpose: verifies sigreturn cannot return to kernel-space addresses or kernel privilege. The SIGUSR1 handler mutates `UCONTEXT_NIA` and optionally clears `MSR_PR`; the parent repeatedly forks children and expects SIGSEGV for invalid return targets, but normal exit when only PR-clear is attempted without changing NIA. Dependencies: `ucontext_t` MSR/NIA macros from `utils.h` side headers and process control. Integration role: hardens signal-return validation logic. Risks/study notes: the address set is architecture-specific to PowerPC virtual layout and assumes `/proc`-visible user/task size conventions; failure classification is by signal 11 exactly.
