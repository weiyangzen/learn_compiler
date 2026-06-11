# Research: sources/bpf-next/fs/nfs/pnfs_nfs.c

Source group: `group-003615-57455bf23ef0`
Grouped report: `Docs/researches/groups/group-003615-57455bf23ef0_research.md`

## `sources/bpf-next/fs/nfs/pnfs_nfs.c`
- Purpose: shared pNFS data-path helpers for file-based layout drivers, especially DS commit bookkeeping and DS client/address cache support reused by layout implementations.
- Important symbols/configuration: RPC cleanup helpers `pnfs_generic_rw_release`, `pnfs_generic_prepare_to_resend_writes`, `pnfs_generic_write_commit_done`, `pnfs_generic_commit_release`; commit-array/bucket management `pnfs_alloc_commit_array`, `pnfs_add_commit_array`, `pnfs_generic_clear_request_commit`, `pnfs_generic_scan_commit_lists`, `pnfs_generic_recover_commit_reqs`, `pnfs_generic_commit_pagelist`; request-to-commit classification `pnfs_layout_mark_request_commit`; DS cache helpers `nfs4_pnfs_ds_add`, `nfs4_pnfs_ds_put`, `nfs4_pnfs_ds_connect`, `nfs4_decode_mp_ds_addr`; sync helper `pnfs_nfs_generic_sync`.
- Dependencies: `pnfs.h` contracts and NFS commit/page APIs from `internal.h`; NFSv4 session support from `nfs4session.h`; network namespace storage via `netns.h`; RPC transport/address helpers; optional symbol-loaded v3 DS connector.
- Integration role: complements `pnfs.c` by handling the lower-level mechanics once a layout driver has decided to use DS I/O. Commit buckets bind `nfs_page` writeback state to particular layout segments and DS commit indices, then launch COMMIT traffic or reschedule work on fallback.
- Risks: commit bookkeeping spans RCU lists, inode commit mutex, lseg refs, and request flag `PG_COMMIT_TO_DS`; incorrect bucket/lseg ownership would leak refs or lose commit work. DS cache logic must also avoid cross-netns sharing while deduplicating equivalent address sets.
- Study notes: the file has two distinct halves. The first half is commit-list accounting around `pnfs_ds_commit_info`; the second half is DS endpoint caching/connection setup. If studying writeback, follow `pnfs_layout_mark_request_commit` -> `pnfs_generic_scan_commit_lists` -> `pnfs_generic_commit_pagelist`.
