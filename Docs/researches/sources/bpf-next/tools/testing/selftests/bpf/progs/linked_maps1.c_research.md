# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_maps1.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_maps1.c`
Purpose: first half of static-linker map merging tests. It defines `map1`, imports `map2`, defines a weak `map_weak`, writes key `1` on sys_enter, and reads key `2` on sys_exit to confirm cross-file shared map objects. Risk focus is link-time compatibility of map declarations rather than per-program logic.
