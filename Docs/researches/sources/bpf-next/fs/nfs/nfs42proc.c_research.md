# Research: sources/bpf-next/fs/nfs/nfs42proc.c

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs42proc.c`
Purpose: client-side NFSv4.2 procedure layer. It wraps RPC setup, stateid selection, retry/error handling, inode/cache updates, and capability downgrades for `ALLOCATE`, `DEALLOCATE`, `ZERO_RANGE`, `COPY`, `OFFLOAD_*`, `COPY_NOTIFY`, `SEEK`, `LAYOUTSTATS`, `LAYOUTERROR`, `CLONE`, and xattr ops.

Important symbols/configuration:
- `_nfs42_proc_fallocate` / `nfs42_proc_allocate` / `deallocate` / `zero_range` gate on `NFS_CAP_*`, set RW stateids, call `nfs4_call_sync`, and update inode/page cache.
- `_nfs42_proc_copy`, `nfs42_proc_copy`, `handle_async_copy`, `process_copy_commit`, `nfs42_copy_dest_done` implement copy offload, including async callback state tracking and commit verifier checks.
- `nfs42_do_offload_cancel_async`, `nfs42_proc_offload_status`, `nfs42_proc_copy_notify` are the async-copy support path.
- `nfs42_proc_llseek` maps `SEEK_HOLE`/`SEEK_DATA` to NFS `SEEK`.
- `nfs42_proc_layoutstats_generic` and `nfs42_proc_layouterror` submit async RPC tasks with custom `rpc_call_ops`.
- xattr frontends `_nfs42_proc_{get,set,list,remove}xattr` marshal pages, update inode attrs, and feed the xattr cache via `nfs4_xattr_cache_add`.

Dependencies:
- Core NFSv4 state/session helpers from `nfs4_fs.h` and related code: `nfs4_set_rw_stateid`, `nfs4_handle_exception`, `nfs4_call_sync`, `nfs4_proc_commit`, sequence helpers.
- Page-cache/inode helpers from generic NFS code: `nfs_sync_inode`, `truncate_pagecache_range`, `nfs_post_op_update_inode*`, `nfs_truncate_last_folio`.
- XDR/RPC procedure tables via `nfs4_procedures[]`.
- Xattr caching from `nfs42xattr.c`.

Integration role: this is the operational bridge between VFS-facing NFSv4.2 features and wire-level XDR code. `nfs4file.c` calls into copy/clone/fallocate/seek paths here; `nfs4client.c` indirectly constrains xattr payload sizing that these functions use.

Risks:
- Retry logic is subtle: many paths translate server errors (`-ENOTSUPP`, `-NFS4ERR_*`) into Linux errno while also mutating capability bits.
- Async copy lifetime is delicate: linked list membership spans destination and possibly source client lists, plus callback completion and timeout polling.
- Cache invalidation is easy to get wrong; several paths manually punch page cache and update inode validity flags.
- Xattr paths allocate page arrays and cache data even for size probes; size/accounting mismatches would be costly.

Study notes: follow one op end-to-end with `nfs42_proc_copy` plus corresponding XDR in `nfs42xdr.c`; that shows the common sequence/stateid/retry pattern used throughout the file.
