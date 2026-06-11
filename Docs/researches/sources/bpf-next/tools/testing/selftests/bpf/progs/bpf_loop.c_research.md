# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_loop.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_loop.c`
Comprehensive `bpf_loop()` test suite: basic summing callback, NULL ctx, invalid flags, nested loops, non-constant callback selection, and stack-preservation checks via `map1`. Key observables are `nr_loops_returned`, `g_output`, and `err`; this file is mainly about helper semantics and verifier/inline correctness.
