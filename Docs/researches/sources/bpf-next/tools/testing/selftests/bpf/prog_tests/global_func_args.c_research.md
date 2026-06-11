# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_func_args.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_func_args.c`
Purpose: checks global subprogram argument passing and side effects through a result map. Important symbols are `test_global_func_args0()`, the `values` map, and the expected cases covering NULL passing, return values, local/global reads and writes, and pointer-to-pointer writes. Dependencies: `test_global_func_args.bpf.o` loaded as `BPF_PROG_TYPE_CGROUP_SKB` plus `pkt_v4` test input. Risks/study notes: the host side is thin; understanding each case needs the paired BPF object.
