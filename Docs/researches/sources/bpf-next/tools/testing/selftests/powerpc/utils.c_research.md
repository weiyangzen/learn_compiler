# Research: sources/bpf-next/tools/testing/selftests/powerpc/utils.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/utils.c`
Purpose: large shared utility library for PowerPC selftests. It covers file IO/parsing helpers, debugfs/sysfs accessors, auxv/HWCAP inspection, CPU affinity selection, platform detection (`is_ppc64le`), perf-event wrappers, hash-vs-radix MMU detection, and signal-handler stack helpers. Integration role: common infrastructure used by nearly every C test in this subset. Risks/study notes: this is a foundational dependency; understanding `read_file[_alloc]`, `parse_*`, `perf_event_open_counter()`, and `pick_online_cpu()` pays off across many tests. Some helpers propagate errors by negative errno and also set `errno`, so callers mix styles.
