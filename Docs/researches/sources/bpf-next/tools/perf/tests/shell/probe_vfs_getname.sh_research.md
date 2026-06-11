# Research: sources/bpf-next/tools/perf/tests/shell/probe_vfs_getname.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/probe_vfs_getname.sh`
Small wrapper around shared probe helpers to add and then remove a `vfs_getname` probe. It sources `lib/probe.sh` and `lib/probe_vfs_getname.sh`, skips when `perf probe` or root/debuginfo prerequisites are absent, and maps `add_probe_vfs_getname` return `1` to a debuginfo-specific skip path. Dependencies are the sourced libraries and kernel probe support. Integration role is a setup/teardown validation for that specific probe helper. Study note: it treats probe-add failure codes semantically instead of raw pass/fail.
