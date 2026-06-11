# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_hashmap_lookup.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_hashmap_lookup.c`
Lookup benchmark using a dynamically configured hash map, randomized multiword key patching, nested `bpf_loop()` calls, and a ring of per-CPU timing slots. Integration role is measuring lookup scalability across `nr_entries` and `nr_loops`; study note is that only `key[0]` is endian-patched in-program while the remainder is preseeded by userspace.
