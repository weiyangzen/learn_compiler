# Research: sources/bpf-next/tools/testing/selftests/prctl/disable-tsc-ctxt-sw-stress-test.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/prctl/disable-tsc-ctxt-sw-stress-test.c`
Purpose: x86 stress test that `PR_SET_TSC` state is respected across context switches. It forks many tasks alternating between `PR_TSC_SIGSEGV` and `PR_TSC_ENABLE`, then loops on `rdtsc()` expecting SIGSEGV or success accordingly. Dependencies: x86 `rdtsc`, `prctl`, signals, and high process count. Integration role: concurrency stress for TSC-disabling semantics. Risks/study notes: intentionally high load, no harness abstraction, and success is mostly “no fatal output.”
