# Research: sources/bpf-next/tools/testing/selftests/sched_ext/minimal.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/minimal.bpf.c`
Purpose: smallest possible sched_ext scheduler definition, containing only a name. Integration: used by multiple harnesses as the default-path scheduler and as a lightweight attach/unattach subject. Study note: good baseline for determining what the kernel supplies when no callbacks are provided.
