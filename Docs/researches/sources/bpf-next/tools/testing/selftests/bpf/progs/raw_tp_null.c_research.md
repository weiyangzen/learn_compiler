# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/raw_tp_null.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/raw_tp_null.c`
Purpose: verify `PTR_MAYBE_NULL` handling on module raw tracepoint arguments. `test_raw_tp_null()` filters by `tid` and uses inline asm to increment `i` differently depending on whether `skb` is null, with comments explaining the dead-code-elimination hazard. Study note: the main signal is codegen/verifier preservation of nullability, not packet logic.
