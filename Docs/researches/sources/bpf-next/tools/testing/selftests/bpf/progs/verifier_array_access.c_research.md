# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_array_access.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_array_access.c`
Purpose: extensive verifier suite for map value bounds, array index refinement, read-only/write-only map permissions, and constant-key elision behavior. Important symbols: several maps (`map_array_ro`, `map_array_wo`, `map_array_pcpu`, `map_array`, `map_hash_48b`) and a mix of naked assembly and C tests. Dependencies/integration: relies heavily on `bpf_map_lookup_elem()` plus `bpf_misc.h` expectation macros. Risks/study: key topics are in-bounds proof for variable indices, permission flags `BPF_F_RDONLY_PROG`/`BPF_F_WRONLY_PROG`, and when constant stack keys allow nullness elision.
