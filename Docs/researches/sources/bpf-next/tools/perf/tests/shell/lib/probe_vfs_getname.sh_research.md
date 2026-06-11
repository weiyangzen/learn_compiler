# Research: sources/bpf-next/tools/perf/tests/shell/lib/probe_vfs_getname.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/probe_vfs_getname.sh`
- Purpose: helper library for probe tests that need a reliable `vfs_getname`-style probe target.
- Important symbols/config: tracks whether `probe:vfs_getname` already exists, provides cleanup, probes `getname_flags` at a discovered source line with several regex fallbacks, and exposes `skip_if_no_debuginfo()` / `skip_no_probe_record_support()`.
- Dependencies/integration: sourced by `test_adding_kernel.sh`.
- Risks/study notes: line-discovery logic is intentionally defensive because kernel source/DWARF differs across versions.
