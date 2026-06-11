# Research: sources/bpf-next/tools/perf/tests/shell/record+probe_libc_inet_pton.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record+probe_libc_inet_pton.sh`
Complex uprobe/backtrace test on libc `inet_pton`. It locates libc from `/proc/self/maps`, adds a probe with `perf probe -x`, records `ping -6 -c 1 ::1` with DWARF callchains, extracts a bounded script fragment, and matches architecture-specific regex patterns for expected frames before deleting the event. Dependencies include root, IPv6 loopback, `perf probe`, `perf record/script`, libc symbol presence, and optional libtraceevent probe-record support. Integration role is functional coverage for uprobes, callchains, and symbolized replay without debuginfo packages. Risks/study notes: heavy regex matching, temp files created with `mktemp -u`, and architecture-specific expected stack shapes.
