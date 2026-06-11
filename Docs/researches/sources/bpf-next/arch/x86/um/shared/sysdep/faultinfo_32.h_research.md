# Research: sources/bpf-next/arch/x86/um/shared/sysdep/faultinfo_32.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/faultinfo_32.h`
Purpose: defines 32-bit fault metadata and helpers. Important symbols: `struct faultinfo`, `FAULT_WRITE`, `FAULT_ADDRESS`, `SEGV_IS_FIXABLE`, `PTRACE_FULL_FAULTINFO`, `___backtrack_faulted`. Integration role: used in signal/stub fault capture and kernel nofault backtracking. Risks/study notes: trap info is richer than legacy ptrace-provided state, hence comments about missing `trap_no`.
