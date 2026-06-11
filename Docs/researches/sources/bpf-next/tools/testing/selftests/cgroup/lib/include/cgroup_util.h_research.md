# Research: sources/bpf-next/tools/testing/selftests/cgroup/lib/include/cgroup_util.h

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/lib/include/cgroup_util.h`
- Purpose: public header for the cgroup test utility layer.
- Important symbols: path-format macros (`CG_THREADS_FILE`, `CG_PATH_FORMAT`), tolerance helpers `values_close()` / `values_close_report()`, and the exported API for cgroup/process/procfs operations.
- Dependencies: couples callers to the global `cg_test_v1_named` mode.
- Integration role: shared contract between the library and all cgroup tests.
- Risks: mode-dependent macros mean behavior can silently differ between v1 named hierarchy fallback and v2.
- Study notes: `values_close_report()` is widely used in resource-accounting tests to tolerate noisy counters while still printing useful failure diagnostics.
