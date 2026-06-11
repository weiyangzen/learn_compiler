# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_init.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_init.c`
Map-initialization test for a `PERCPU_HASH` updated exactly once by a target PID. Globals `inKey`, `inValue`, and `inPid` parameterize the update. It integrates as a harness-side check that per-CPU map values initialize and persist as expected.
