# Research: sources/bpf-next/tools/lib/api/fs/fs.c

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/fs/fs.c`
- Purpose: generic filesystem mountpoint discovery/mount helpers plus file/sysfs/procfs read-write utilities.
- Important symbols: `struct fs`, `FS(...)` macro generating `sysfs__mountpoint()` etc., mount discovery via env override/known paths/`/proc/mounts`, `filename__read_*`, `sysfs__read_*`, `sysfs__write_int`, `sysctl__read_int`.
- Dependencies: libc, `statfs`, `mount`, pthread once/mutex, internal `io` and debug helpers.
- Integration role: core substrate for many tools to find debugfs/tracefs/sysfs/procfs/bpf fs and interact with text files safely enough.
- Risks: `mount_overload()` is buggy because `snprintf(upper_name, name_len, ...)` uses too-small size and likely truncates env var names; `filename__write_int()` writes full 64-byte buffer, not string length; some helpers silently return generic `-1` rather than preserving errno discipline.
- Study notes: this file is important because many higher-level helpers inherit its semantics and bugs; read comments around env overrides and trace/debugfs fallback carefully.
