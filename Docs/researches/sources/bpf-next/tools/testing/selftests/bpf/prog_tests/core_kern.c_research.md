# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_kern.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_kern.c`
- Purpose: smoke-tests a lightweight skeleton (`.lskel`) CO-RE program by opening/loading, attaching `core_relo_proto`, triggering tracepoints with `usleep(1)`, and checking three `proto_out[]` booleans.
- Dependencies/integration: depends on `core_kern.lskel.h` only. Risks/study notes: minimal harness; all semantics live in the BPF program and generated lightweight skeleton interface.
