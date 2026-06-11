# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_value_ptr_arith.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_value_ptr_arith.c`
- Purpose: extensive test matrix for pointer arithmetic on map values: known/unknown scalar adds/subtracts, mixed-map path joins, bounds preservation, tainting, 32-bit packet-pointer arithmetic, and unprivileged sanitization.
- Key symbols: `map_array_48b`, `map_hash_16b`, `map_hash_48b`, many `value_ptr_*`, `unknown_scalar_*`, `upper_oob_*`, `lower_oob_*`, and sanitation tests with `__xlated_unpriv`.
- Dependencies/integration: exercises `bpf_map_lookup_elem`, `bpf_map_delete_elem`, direct packet access in TC, and `bpf_get_prandom_u32`; relies heavily on verifier pointer-range reasoning.
- Risks/study notes: one of the densest verifier arithmetic suites; study by category rather than linearly, because tests differ mainly in how path joins affect scalar equivalence and allowed offset ranges.
