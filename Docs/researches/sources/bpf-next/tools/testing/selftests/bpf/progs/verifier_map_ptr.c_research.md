# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ptr.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ptr.c`
Tests direct `bpf_map *` pointer reads, invalid writes, member-offset validation, and unsupported ALU mixing with map pointers. Important symbols are `map_array_48b`, `map_hash_16b`, and the tests reading `struct bpf_map` fields or passing map pointers through arithmetic before helper calls. Integration role is privileged verifier coverage for exposed map metadata pointers; study notes are that some reads are CAP-gated and only a narrow read-only access pattern is supported.
