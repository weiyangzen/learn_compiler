# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/map_in_map_btf.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_in_map_btf.c`
Purpose: validates BTF-rich values inside map-in-map setups. An outer array-of-maps yields an inner array whose value contains a list head and spin lock; on a matching PID, the program allocates `node_data` and pushes it into the inner value’s list once. Risk focus is verifier understanding of BTF-described inner-map value layout.
