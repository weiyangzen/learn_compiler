# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-context-force-tm.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-context-force-tm.c`
Purpose: hostile test that raises a signal, forces `MSR[TS]` in the signal context, and recovers from ensuing segfaults to repeat many times. It leaks signal-stack memory intentionally, uses `getcontext`/`setcontext` to restart after faults, and forks in the handler to amplify odd paths. Integration role: robustness/crash test for kernel recheckpoint behavior when returning from a signal with TM bits forced. Risks/study notes: by design it never “fails” semantically; kernel crash/hang is the bug. The memory leak and signal-stack churn are intentional.
