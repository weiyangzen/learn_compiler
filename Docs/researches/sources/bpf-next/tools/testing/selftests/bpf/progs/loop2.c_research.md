# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/loop2.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop2.c`
Purpose: tests a `while (true)` loop with data-dependent increments and a bound established by `if (i > 40) break;`. Integration role: small raw-tracepoint bounded-loop example. Risk focus is verifier recognition of termination.
