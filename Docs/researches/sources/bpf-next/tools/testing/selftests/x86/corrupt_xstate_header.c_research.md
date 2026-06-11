# Research: sources/bpf-next/tools/testing/selftests/x86/corrupt_xstate_header.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/corrupt_xstate_header.c`
- Purpose: corrupts reserved bytes in the XSTATE header of a signal frame to verify the kernel survives scheduling and signal return.
- Important symbols/config: `xsave_enabled()` CPUID probe; `sigusr1()` mutates `fpregs + 512`; `sigsegv()` only logs.
- Dependencies: XSAVE-enabled kernel/userspace, `helpers.h`, signals, `sched_setaffinity`.
- Integration role: regression test for kernel robustness when userland hands back malformed extended-state metadata.
- Risks: success criterion is weakly observable in-process; comments note kernel warnings are the main failure signal; uses fixed offset assumptions into the signal frame.
- Study notes: forcing fork/same-CPU scheduling is intended to exercise restore paths after the signal corruption.
