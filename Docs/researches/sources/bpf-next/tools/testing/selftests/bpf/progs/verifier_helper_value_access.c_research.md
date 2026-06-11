# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_value_access.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_value_access.c`
- Purpose: validates helper access to map values and adjusted map-value pointers with constant and variable offsets.
- Important symbols/config: maps `map_hash_16b`, `map_hash_48b`, `map_hash_8b`; tests cover full/partial/zero/out-of-bounds ranges for helper reads, adjusted pointers into subfields (`test_val.foo`, `other_val.bar`), variable offset boundedness, and map helper calls taking map-value pointers as keys/values.
- Dependencies/integration: primarily uses `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_probe_read_kernel`, and `bpf_trace_printk`.
- Risks/study notes: this is the map-value analogue of variable-length/ctx-memory tests. The verifier must track both base object size and any fixed/variable pointer adjustment before validating helper memory args.
