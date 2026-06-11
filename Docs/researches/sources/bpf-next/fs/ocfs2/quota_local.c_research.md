# Research: sources/bpf-next/fs/ocfs2/quota_local.c

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/quota_local.c`
- Purpose: Manages per-node local quota files: on-disk layout math, chunk bitmap loading, local dquot allocation/free, quota recovery after node failure, and quota format registration.
- Important symbols: `ol_*` helpers compute chunk/block/offset layout inside local quota files; `ocfs2_modify_bh()` is the generic “start transaction, modify quota block, dirty” helper; `ocfs2_local_check_quota_file()` validates local/global quota headers; `ocfs2_begin_quota_recovery()` / `ocfs2_finish_quota_recovery()` collect and replay orphaned local quota usage into the global file; `ocfs2_local_read_info()` loads both global info and local chunk state, marks the local file dirty/in-use; `ocfs2_create_local_dquot()` allocates a slot in the chunk bitmap; `ocfs2_local_release_dquot()` frees it.
- Dependencies/configuration: Depends on `quota_global.c` for global quota metadata and release/sync operations, on OCFS2 inode/extent/journal helpers, and on local cache slabs like `ocfs2_qf_chunk_cachep`. `ocfs2_quota_format` registers `QFMT_OCFS2` with the quota core.
- Integration role: This is the fast node-local delta layer. Each node writes its own local modifications cheaply, then global sync/recovery consumes those deltas and maintains cluster-wide correctness.
- Risks: File layout calculations must stay exact; recovery walks raw bitmaps and disk entries and assumes journal replay already stabilized the file; chunk growth updates both file size and metadata, so partial failure handling matters; `ocfs2_local_free_info()` only marks the file clean if every entry is free and no recovery remains pending.
- Study notes: Follow `ocfs2_local_read_info()` to understand mount-time initialization, then `ocfs2_create_local_dquot()` / `ocfs2_local_write_dquot()` for steady-state writes, and finally `ocfs2_recover_local_quota_file()` for crash recovery semantics.
