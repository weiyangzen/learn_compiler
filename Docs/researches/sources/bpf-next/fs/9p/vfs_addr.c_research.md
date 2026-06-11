# Research: sources/bpf-next/fs/9p/vfs_addr.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/vfs_addr.c`
- Purpose: netfs-backed address-space operations for 9P cached and uncached I/O, translating read/write subrequests into `p9_client_read()` / `p9_client_write()`.
- Dependencies/integration: plugs into `netfs_request_ops` and `address_space_operations`; relies on open/writeback fids from fid lists. Risks/study notes: writeback gets its fid lazily in `v9fs_begin_writeback()`; missing writable fids are treated as WARN-level logic failures.
