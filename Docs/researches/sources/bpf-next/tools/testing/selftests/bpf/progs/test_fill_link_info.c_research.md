# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_fill_link_info.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_fill_link_info.c`
Loader/link-info test containing programs in multiple attach-section families and a dummy `unused()` function that forces selected `__kconfig` externs into object BTF. Important symbols are the weak `CONFIG_*` externs and section variants like `kprobe.multi`, `uprobe.multi`, `tracepoint`, and `perf_event`. Its integration role is to test libbpf/kernel link metadata population rather than program behavior.
