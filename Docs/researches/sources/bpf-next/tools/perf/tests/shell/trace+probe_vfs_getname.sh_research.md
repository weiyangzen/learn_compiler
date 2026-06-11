# Research: sources/bpf-next/tools/perf/tests/shell/trace+probe_vfs_getname.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/trace+probe_vfs_getname.sh`
End-to-end test for probe-assisted filename beautification in `perf trace`. It adds the `vfs_getname` probe, discovers `open/openat` syscall events from `perf list tracepoint`, traces `touch <tmpfile>`, and greps for a formatted syscall line where `filename:` matches the temp file and flags/mode are beautified. Dependencies are root, `perf trace`, probe support, and `PERF_CONFIG=/dev/null` to stabilize formatting. Integration role is integration coverage between probe augmentation and syscall argument rendering. Risk: very strict regex over trace output.
