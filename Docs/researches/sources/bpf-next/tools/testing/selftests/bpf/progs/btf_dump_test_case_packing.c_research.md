# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_packing.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_dump_test_case_packing.c`
Golden test for when the dumper should emit `__attribute__((packed))`, including nested packed structs/unions and alignment edge cases. Main study note is that source definitions may differ from expected normalized output.
