# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/connect_ping.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/connect_ping.c`
Purpose: simple coverage for cgroup connect hooks used by ping-related tests, tracking invocation counts and optional bind failures. Key globals are `do_bind`, `has_error`, `invocations_v4`, `invocations_v6`; both programs call `bpf_bind()` conditionally and use atomic increments, integrating as observable stateful test probes with low logic complexity but shared-global race sensitivity.
