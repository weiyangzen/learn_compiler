# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ret_val.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ret_val.c`
Small suite around helper-return handling for `bpf_map_lookup_elem()` and bad pseudo-map-FD loads. Important symbols are `map_hash_8b`, the raw `BPF_PSEUDO_MAP_FD` encoding for an invalid FD, and the reject cases for dereferencing nullable results or misaligned map-value writes. Integration role is classic verifier contract testing: helper inputs must be valid map FDs and nullable helper returns must be checked before access.
