# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_maps2.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_maps2.c`
Purpose: second half of the same map-linking tests. It defines `map2`, imports `map1` using typedef aliases for key/value types, defines the losing weak `map_weak`, writes key `2`, and reads key `1`. Study note: the comments document that typedefs/modifiers are ignored for structural map-type comparison.
