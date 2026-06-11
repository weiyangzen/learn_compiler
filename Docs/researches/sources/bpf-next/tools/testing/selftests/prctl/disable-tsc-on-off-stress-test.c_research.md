# Research: sources/bpf-next/tools/testing/selftests/prctl/disable-tsc-on-off-stress-test.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/prctl/disable-tsc-on-off-stress-test.c`
Purpose: x86 stress test for repeated in-process toggling of TSC availability with `prctl`. A SIGSEGV handler re-enables TSC and re-tests `rdtsc()`, while the main loop alternates enabled/disabled states. Integration role: verifies immediate effect of `PR_SET_TSC` under rapid toggling. Risks/study notes: uses a global `should_segv` flag without synchronization, acceptable in single-threaded process context.
