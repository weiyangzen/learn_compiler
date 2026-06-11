# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/dummy_st_ops_fail.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/dummy_st_ops_fail.c`
Purpose: negative struct_ops attach test proving sleepable attachment to unsupported member is rejected. Important symbols are failing program `test_unsupported_field_sleepable()` with `SEC("struct_ops.s/test_2")` and instance `dummy_1`; integration is purely verifier/loader validation of struct_ops member capability.
