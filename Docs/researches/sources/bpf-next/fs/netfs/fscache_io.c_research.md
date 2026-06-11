# Research: sources/bpf-next/fs/netfs/fscache_io.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/fscache_io.c`
Purpose: cache I/O entrypoints that wait for cookie readiness, begin read/write operations, clear folio/page cache-private markers, write pagecache ranges to cache storage, and resize backing cache objects. Important symbols: `fscache_wait_for_operation()`, internal `fscache_begin_operation()`, `__fscache_begin_read_operation()`, `__fscache_begin_write_operation()`, `__fscache_write_to_cache()`, `__fscache_resize_cookie()`, and `struct fscache_write_request`. Dependencies/integration: binds `struct fscache_cookie` to `struct netfs_cache_resources` and backend `cres->ops` methods (`begin_operation`, `prepare_write`, `read`, `resize_cookie`); risks are state waits/timeouts, cleanup paths around async termination, and the apparent call mismatch where `fscache_wreq_done()` calls `fscache_clear_page_bits()` with four arguments while the visible definition/export has three.
