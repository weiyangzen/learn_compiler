# Research: sources/bpf-next/tools/testing/selftests/cgroup/lib/cgroup_util.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/lib/cgroup_util.c`
- Purpose: shared support library for cgroup selftests: path construction, file I/O, cgroup creation/destruction, process migration, clone3 helpers, procfs reads, and inotify waiting.
- Important symbols: `cg_read()/cg_write()` wrap control files; `cg_find_root()` parses `/proc/self/mounts` to locate cgroup v1/v2 roots; `cg_run()` and `cg_run_nowait()` place work into cgroups; `clone_into_cgroup()` exposes `CLONE_INTO_CGROUP`; `cg_killall()` and `cg_destroy()` handle teardown; `cg_prepare_for_wait()` / `memcg_prepare_for_wait()` build inotify waits.
- Dependencies: generic UNIX syscalls plus clone3 selftest headers; behavior depends on `cg_test_v1_named` for thread-file and `/proc/*/cgroup` formatting.
- Integration role: this is the substrate almost every cgroup test uses, which keeps controller-specific files small and mostly declarative.
- Risks: some helpers leak allocations (`cg_control()` result passed directly into `inotify_add_watch()`); mount parsing is simplistic tokenization; many interfaces return `-errno` or plain `-1` inconsistently.
- Study notes: understanding this file first makes the controller tests much easier, because most “interesting” actions are one-line wrappers around these helpers.
