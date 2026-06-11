# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func15.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func15.c`
Two verifier-negative precision tests around return register `R0`. The first mutates a local via `foo()` then returns it in a program type with constrained return range; the second is naked assembly checking precision marking and pruning across branch/fallthrough paths. Integration-wise it targets verifier precision tracking, not business logic.
