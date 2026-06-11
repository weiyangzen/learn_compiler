# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_pinning_htab.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_pinning_htab.c`
Hash-map pinning-related definition test for timer-bearing hash maps, one preallocated and one `BPF_F_NO_PREALLOC`. Important value type is `struct timer_val { struct bpf_timer timer; }`. The file exists to validate pinning/creation behavior for htab variants carrying timers.
