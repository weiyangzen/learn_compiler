# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_map_in_map.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_map_in_map.c`
Map-in-map BTF declaration test covering array-of-maps, hash-of-maps, dynamic inner-map templates (`BPF_F_INNER_MAP`), and reuseport sockarray inners. `handle__sys_enter()` looks up inner maps from three outers and updates them, so the main integration role is validating map-definition compatibility and BTF-described inner-map typing.
