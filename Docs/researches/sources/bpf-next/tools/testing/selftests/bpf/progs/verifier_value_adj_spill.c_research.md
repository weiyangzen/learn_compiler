# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_value_adj_spill.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_value_adj_spill.c`
- Purpose: focused spill/fill tests after map-value pointer adjustments and `map_value_or_null` preservation on spill.
- Key symbols: same `test_val`/`map_hash_48b` setup as `verifier_value.c`; `is_marked_on_register_spilling` spills `r0` before null check/use.
- Dependencies/integration: again depends on `bpf_map_lookup_elem` and verifier pointer-state tracking.
- Risks/study notes: narrower than `verifier_value.c`; useful when debugging how spill slots encode nullable map-value types.
