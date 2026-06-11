# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_lookup_and_delete.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_lookup_and_delete.c`
Simple hash-map update test gated by a target PID on a `sys_enter_getpgid` tracepoint. It writes `set_key`/`set_value` into `hash_map` with `BPF_NOEXIST`. The file is used to exercise map lookup-and-delete-related harness logic, though the BPF side only performs update.
