# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_build_id.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_build_id.c`
- Purpose: tests build-ID stack maps in a non-NMI context, verifying consistency between stack ID maps and that at least one collected frame matches the build ID of `urandom_read`.
- Important symbols: retry loop around `build_id_matches`; uses `control_map` to stop collection, `compare_map_keys()` for map correspondence, and `compare_stack_ips()` to compare build-id and raw-IP maps.
- Dependencies: `test_stacktrace_build_id.skel.h`, helper utilities from `test_progs.h`, external helper binary `./urandom_read`, and shelling out to `dd`/`system()`.
- Integration role: userspace driver for a tracepoint/perf-style stack collector, reading kernel-generated build-id entries back through libbpf APIs.
- Risks/study notes: explicitly acknowledges racy `stack_map_get_build_id_offset()` behavior; depends on external binary presence and shell commands; uses only one retry before failing.
