# Research: sources/bpf-next/fs/nfs/cache_lib.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/cache_lib.c`
- Purpose: shared helper layer for NFS client caches, covering userspace cache upcalls, deferred-request lifetime management, and pipefs registration.
- Important symbols: `nfs_cache_upcall()` launches `nfs_cache_getent_prog`; `nfs_cache_defer_req_alloc()`, `nfs_cache_defer_req_put()`, and `nfs_cache_wait_for_upcall()` manage deferred cache misses; `nfs_cache_register_net()` / `nfs_cache_unregister_net()` bind a `cache_detail` into rpc_pipefs.
- Dependencies: `call_usermodehelper`, SUNRPC cache APIs, rpc_pipe_fs superblock lookup helpers, and net namespaces.
- Integration role: reusable infrastructure for individual NFS cache implementations that need a standard userspace helper and deferred retry path.
- Risks: `nfs_cache_upcall()` permanently disables further upcalls by zeroing `nfs_cache_getent_prog[0]` on `-ENOENT` or `-EACCES`; waits are bounded only by the module parameter `cache_getent_timeout`.
- Study notes: deferred requests are completion-based wrappers around `cache_req.defer`; revisit callback just completes and drops the reference.
