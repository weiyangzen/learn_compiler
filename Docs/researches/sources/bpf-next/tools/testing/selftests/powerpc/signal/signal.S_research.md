# Research: sources/bpf-next/tools/testing/selftests/powerpc/signal/signal.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/signal/signal.S`
Purpose: assembly helpers that send signals to self, both normally and from a suspended transaction. `signal_self` issues `kill`, while `tm_signal_self` begins a transaction, suspends, performs `kill`, stores the syscall return through a pointer, aborts, and lets TM cleanup drive control flow back to the failure label. Dependencies: `basic_asm.h` stack macros and PowerPC TM instructions. Integration role: low-level ABI helpers used by `signal.c` and `signal_tm.c` to avoid libc interference and precisely control TM state. Risks/study notes: `tm_signal_self` expects not to execute code after `tresume.` in the doomed transaction; reasoning about its return values requires following the abort/cleanup path carefully.
