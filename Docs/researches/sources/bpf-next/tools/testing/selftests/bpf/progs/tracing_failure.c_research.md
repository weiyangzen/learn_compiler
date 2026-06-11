# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_failure.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_failure.c`
Purpose: negative tracing attach coverage. Important symbols: optional attach sections `?fentry/...` and `?fexit/...` for `bpf_spin_lock`, `bpf_spin_unlock`, `__rcu_read_lock`, and `do_exit`. Dependencies/integration: section syntax indicates attach failures are tolerated/expected by the test harness. Risks/study: file is about forbidden or nonsensical tracing targets, not runtime logic.
