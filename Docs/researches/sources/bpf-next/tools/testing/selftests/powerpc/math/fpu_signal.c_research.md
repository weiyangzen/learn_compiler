# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_signal.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_signal.c`
Purpose: verify that signal-delivered FPU state in `ucontext_t` matches the thread’s live register contents. Important pieces are the `signal_fpu_sig()` handler that inspects `mc->fp_regs`, the worker loop built on `preempt_fpu()`, and repeated `pthread_kill(..., SIGUSR1)` rounds. Integration is with the same assembly worker used for preemption tests; risks are timing, signal-delivery races, and the deliberate omission of `f30/f31` because scratch use makes them unreliable here.
