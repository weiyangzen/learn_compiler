# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_and.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_and.c`
Purpose: verifier tests around bitwise AND on scalar/map-offset reasoning. Important symbols: hash map `map_hash_48b`, failing naked programs for negative-number masking and range-check issues, and succeeding `known_subreg_with_unknown_reg`. Dependencies/integration: relies on `bpf_map_lookup_elem()` and verifier annotations. Risks/study: central theme is whether AND/refinement preserves safe bounds for later pointer arithmetic.
