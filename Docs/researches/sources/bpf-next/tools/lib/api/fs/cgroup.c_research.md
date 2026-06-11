# Research: sources/bpf-next/tools/lib/api/fs/cgroup.c

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/fs/cgroup.c`
- Purpose: locate a cgroup v1 subsystem mountpoint, with cgroup v2 fallback and one-entry cache.
- Important symbols: `struct cgroupfs_cache_entry`, static `cached`, `cgroupfs_find_mountpoint()`.
- Dependencies: parses `/proc/mounts`; uses `fs.h` for `PATH_MAX`.
- Integration role: utility for tools that need to discover where a cgroup controller is mounted.
- Risks: cache is global and not thread-safe; only caches last subsystem; string parsing is ad hoc and may be brittle; fallback to v2 path is generic and may not satisfy controller-specific expectations.
- Study notes: logic intentionally prefers a matching v1 hierarchy if present, otherwise remembers a v2 mount discovered during scan.
