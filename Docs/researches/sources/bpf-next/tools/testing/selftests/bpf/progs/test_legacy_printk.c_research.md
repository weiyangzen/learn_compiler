# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_legacy_printk.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_legacy_printk.c`
Compatibility test for `bpf_printk()` on legacy kernels, especially around `BPF_NO_GLOBAL_DATA` and `.rodata.str1.1` handling. Important pieces are the map-backed “legacy” path versus global-variable “modern” path, with both only firing for a target PID. It integrates as libbpf loader behavior coverage for old kernels.
