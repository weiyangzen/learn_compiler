# Research: sources/bcc/tests/python/test_uprobes.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_uprobes.py`
- Purpose: end-to-end uprobe/uretprobe tests on shared libraries, binaries, and mount-namespace-isolated paths.
- Important symbols/configuration: array `stats`, helper `incr`; probes on `malloc_stats`, Python `_start`, and `/tmp/libz.so.1:zlibVersion` inside a child mount namespace.
- Dependencies: `bcc`, `ctypes`, `subprocess`, `shutil`, `ldconfig`, namespace syscalls through libc.
- Integration role: covers symbol resolution by library name/path, PID filtering, detach APIs, and mount-namespace path resolution.
- Risks: `mount_namespace` test is complex and permission-sensitive. Library lookup logic scans `ldconfig -p` output heuristically.
- Study notes: strong reference for real-world uprobe attachment variants, especially namespace-relative library paths.
