# Research: sources/bpf-next/tools/perf/tests/shell/record+script_probe_vfs_getname.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record+script_probe_vfs_getname.sh`
End-to-end test for recording a `probe:vfs_getname*` event and inspecting it via `perf script`. It adds the probe via shared helpers, records a `touch` on a temp file, and greps for a scripted record containing `pathname="<tempfile>"`. Dependencies are root, probe support, libtraceevent for record support, and the shared `probe_vfs_getname` library. Integration role is validation that the probe event lands in perf.data and is rendered correctly by `perf script`. Risk: the grep pattern is strict about field order and formatting.
