# Research: sources/bpf-next/tools/testing/selftests/rseq/basic_test.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/basic_test.c`
Purpose: basic smoke test for current CPU/node accessors provided by rseq.

Important symbols/configuration: `test_cpu_pointer()` iterates through allowed affinity CPUs, pins the process to each one, and checks `sched_getcpu()`, `rseq_current_cpu()`, `rseq_current_cpu_raw()`, `rseq_cpu_start()`, and node helpers.

Dependencies/integration: depends on `rseq.h`, scheduler affinity, and successful rseq registration.

Risks: it mutates process affinity repeatedly and assumes those syscalls succeed for every allowed CPU. There is no kselftest wrapper; failure is via `assert()` or `-1` exit.

Study notes: this is the simplest visible consumer of the rseq library and a good starting point for studying its basic thread registration contract.
