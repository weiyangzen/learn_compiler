# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/debugfs.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/debugfs.h`
- Purpose: declares debugfs lifecycle helpers and defines macros that generate common debugfs file operations.
- Important symbols: `wl1271_debugfs_init/exit/reset/update_stats`, `DEBUGFS_FORMAT_BUFFER_SIZE`, `DEBUGFS_READONLY_FILE`, `DEBUGFS_ADD`, `DEBUGFS_ADD_PREFIX`, and firmware-stats helper macros.
- Integration role: `debugfs.c` uses these macros to reduce boilerplate for simple read-only files and per-stat accessors; other chip-specific code can reuse the same patterns.
- Dependencies: requires `wlcore.h` for `struct wl1271`; macro bodies depend on kernel debugfs/simple file helpers and `wl1271_format_buffer()`.
- Risks/study notes: permissions in `DEBUGFS_ADD`/`DEBUGFS_ADD_PREFIX` are hardcoded as `0400`, but write handlers still exist for many files because `file_operations` include `.write`; the actual accessibility depends on how debugfs honors mode bits, so both mode and ops matter when auditing exposure.
