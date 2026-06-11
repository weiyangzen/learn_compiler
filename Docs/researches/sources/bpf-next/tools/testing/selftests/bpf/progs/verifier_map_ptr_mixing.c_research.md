# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ptr_mixing.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ptr_mixing.c`
Covers merging different map-pointer sources through calls and branches, including map pointers used for `bpf_map_lookup_elem()` and `bpf_tail_call()`. Important symbols are the array/hash/map-in-map maps, two `PROG_ARRAY` definitions with fixed auxiliary programs, and the top-level tests that intentionally merge either compatible or incompatible map identities. Integration role is pointer-type unification/pruning coverage; main risk is the verifier over-generalizing distinct map pointers and permitting wrong helper usage or unsafe tail-call targets.
