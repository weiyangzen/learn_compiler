# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_retro.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_retro.c`
Retroactive CO-RE test using a minimal `task_struct` with `preserve_access_index` and two array maps: one for expected TGID and one for results. `handle_sys_enter` filters to the test process, reads `tgid` through `BPF_CORE_READ`, and writes it into `results`. Integration-wise this checks that older-style CO-RE access against kernel task fields still works with map-based result capture; risk is low and centered on task layout assumptions.
