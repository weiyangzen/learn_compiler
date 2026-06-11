# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_tailcall.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_tailcall.c`
- Purpose: negative verifier test ensuring `bpf_tail_call` rejects non-`PROG_ARRAY` maps.
- Key symbols: `map_array` is intentionally `BPF_MAP_TYPE_ARRAY`; `invalid_map_for_tail_call` expects `"expected prog array map for tail call"`.
- Dependencies/integration: minimal socket program using inline asm and `bpf_tail_call`.
- Risks/study notes: tiny but ABI-relevant because it locks in helper argument type checking.
