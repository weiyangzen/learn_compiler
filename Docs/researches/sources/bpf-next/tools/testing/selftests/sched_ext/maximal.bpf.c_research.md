# Research: sources/bpf-next/tools/testing/selftests/sched_ext/maximal.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/maximal.bpf.c`
Purpose: “everything defined” scheduler that exercises loadability of nearly the full `sched_ext_ops` surface. Key symbols: every callback stub, tracepoint prog `maximal_sched_switch`, cgroup hooks, `maximal_init()` creating DSQ 0, and `maximal_ops`. Dependencies/integration: broad API coverage against `scx/common.bpf.h`; callbacks mostly no-op. Study note: this is an ABI/verification smoke test more than a behavior test.
