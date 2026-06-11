# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/jit_probe_mem.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/jit_probe_mem.c`
Purpose: validates JITed probe-memory behavior through one BPF test program and a simple sum check. Important symbols are `jit_probe_mem__open_and_load()`, test-run of `test_jit_probe_mem`, and expected `skel->data->total_sum == 192`. Dependencies: `pkt_v4` and `jit_probe_mem.skel.h`. Risks/study notes: host side is just a regression oracle.
