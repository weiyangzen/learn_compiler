# Research: sources/bpf-next/tools/lib/api/fs/fs.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/fs/fs.h`
- Purpose: public declarations for filesystem discovery and text-file I/O helpers.
- Important symbols: `FS(name)` declaration macro expansion, `PATH_MAX` fallback, mountpoint APIs, `cgroupfs_find_mountpoint()`, `filename__*`, `procfs__read_str`, `sysfs__*`, `sysctl__read_int`.
- Dependencies: `<stdbool.h>`, `<unistd.h>`.
- Integration role: libapi’s public fs helper surface.
- Risks: APIs are thin and inherit unit/format assumptions from sysfs/procfs files; return conventions vary between negative errno and plain `-1`.
- Study notes: comments document caching behavior of `xxxx__mountpoint()` and `xxxx__mount()`.
