# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list.c`
Purpose: positive coverage for intrusive BPF linked lists, object allocation, and nested list ownership. Helpers `list_push_pop`, `list_push_pop_multiple`, and `list_in_list` exercise front/back push-pop semantics, nested lists inside objects, release-on-unlock behavior, map/global/map-in-map heads, and array-head special cases. Risks: all operations require the correct lock and strict `bpf_obj_drop()` cleanup; this file is a good study source for the intended ownership model.
