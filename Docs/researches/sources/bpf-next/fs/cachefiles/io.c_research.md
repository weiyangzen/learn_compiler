# Research: sources/bpf-next/fs/cachefiles/io.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/io.c`
- **Purpose:** Implements the netfs cache I/O backend for CacheFiles using `kiocb` direct I/O reads/writes and range occupancy queries.
- **Important symbols:** `struct cachefiles_kiocb`, `cachefiles_read_complete()`, `cachefiles_read()`, `cachefiles_query_occupancy()`, `cachefiles_write_complete()`, `__cachefiles_write()`, `cachefiles_write()`, `cachefiles_do_prepare_read()`, `__cachefiles_prepare_write()`, `cachefiles_issue_write()`, `cachefiles_end_operation()`, `cachefiles_begin_operation()`, `cachefiles_netfs_cache_ops`.
- **Dependencies:** netfs/FS-Cache request model, VFS `read_iter`/`write_iter`, `SEEK_DATA`/`SEEK_HOLE`, direct-I/O alignment (`CACHEFILES_DIO_BLOCK_SIZE`), fault injection, secure creds.
- **Integration role:** Converts netfs subrequests into cache file I/O, including partial-cache detection, zero-filling holes, deciding download-vs-cache reads, and prealloc/culling-aware write preparation.
- **Risks:** Direct-I/O alignment is strict; misfit writes are rejected with `-ENOBUFS`. Async completion and `object`/`file` lifetime are refcounted manually. Read behavior also depends on invalidation counters to reject stale data.
- **Study notes:** The most important logic is `cachefiles_do_prepare_read()` and `__cachefiles_prepare_write()`: they encode when the cache can satisfy a request and when the caller must download or punch holes/cull.
