# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list.h

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list.h`
Purpose: shared ABI/configuration for linked-list tests. It defines `bar`, `foo`, `map_value`, array maps, an array-of-maps preinitialized with `inner_map`, and hidden global spin locks/list heads via `private()`. Key study note: `__contains(type, member)` annotations are central because the verifier uses them to type-check list heads against node members.
