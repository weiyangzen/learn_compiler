# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cb_refs.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cb_refs.c`
Reference-tracking tests around callbacks and kfunc refs: `underflow_prog`, `leak_prog`, `nested_cb`, and `non_cb_transfer_ref` intentionally stress acquire/release accounting across `bpf_for_each_map_elem()` callbacks and map kptr exchange. Integration role is verifier/lifetime correctness for callback frames.
