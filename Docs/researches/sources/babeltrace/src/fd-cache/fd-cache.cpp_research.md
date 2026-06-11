# Research: sources/babeltrace/src/fd-cache/fd-cache.cpp

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/fd-cache/fd-cache.cpp`
- Purpose: implements a small file-descriptor cache keyed by device/inode so repeated opens of the same file reuse an FD until the last handle is released.
- Important symbols: `struct file_key`, `struct fd_handle_internal`, `bt_fd_cache_init/fini`, `bt_fd_cache_get_handle()`, `bt_fd_cache_put_handle()`, plus hash/equality/destroy helpers.
- Dependencies: GLib hash table, POSIX `stat/open/close`, logging/assert support.
- Integration role: provides stable FD reuse across components that reopen files frequently; using `(dev, ino)` instead of path allows detection of replaced files at the same pathname.
- Risks: `bt_fd_cache_put_handle()` closes the FD manually and then removes the hash entry, whose destroy callback will also attempt to close unless the internal fd has been set to `-1`; visible code does not set it to `-1` before removal, so this is a likely double-close bug path.
- Study notes: the inode-based keying is the main design choice to notice; it is specifically meant to avoid stale reuse after file replacement.
