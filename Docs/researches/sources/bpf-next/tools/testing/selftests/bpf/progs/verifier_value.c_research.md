# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_value.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_value.c`
- Purpose: tests map-value pointer behavior for cleared call registers, unaligned loads/stores under `BPF_F_ANY_ALIGNMENT`, and spill/fill preservation.
- Key symbols: `struct test_val`, `map_hash_48b`, four socket tests around lookup result `r0`.
- Dependencies/integration: uses `bpf_map_lookup_elem` and direct map value accesses; privileged/unprivileged outcomes differ when pointer leakage is possible.
- Risks/study notes: asserts that map-value provenance survives register spilling; good minimal reference for unaligned map-value accesses in selftests.
