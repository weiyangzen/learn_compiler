# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list_fail.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list_fail.c`
Purpose: exhaustive negative suite for linked-list verifier rules. Macro-generated programs cover missing locks, wrong locks across object/global/map/inner-map heads, unsupported prog types, bad object creation/release calls, use-after-drop/unlock, double insertion, wrong node/head/value types or offsets, and invalid pop-result handling. Integration role: this is the failure-spec for the APIs exercised positively in `linked_list.c`.
