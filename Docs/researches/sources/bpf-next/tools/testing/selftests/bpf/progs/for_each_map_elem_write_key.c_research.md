# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_map_elem_write_key.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_map_elem_write_key.c`
Purpose: negative test proving iterator callback cannot write through the key pointer. Important symbols are single-entry `array_map`, callback `check_array_elem()` misusing `bpf_get_current_comm(key, ...)`, and `test_map_key_write()`; integration is verifier enforcement of key immutability.
