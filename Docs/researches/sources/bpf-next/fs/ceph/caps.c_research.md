# Research: sources/bpf-next/fs/ceph/caps.c

Source group: `group-003552-1ad1ace92d91`
Grouped report: `Docs/researches/groups/group-003552-1ad1ace92d91_research.md`

## `sources/bpf-next/fs/ceph/caps.c`
Ceph capability engine: capability allocation, tracking, flushing, revocation, import/export, waiting, and fsync/writeback coordination.

- Purpose: manages the client-side state machine for MDS-issued caps that authorize cached metadata/data access and async metadata flushes.
- Important symbols:
  - Debug/representation: `ceph_cap_string`, `gcap_string`.
  - Cap pool management: `ceph_caps_init`, `ceph_caps_finalize`, `ceph_reserve_caps`, `ceph_get_cap`, `ceph_put_cap`.
  - Per-inode cap tree/state: `__get_cap_for_mds`, `ceph_add_cap`, `__ceph_remove_cap`, `ceph_remove_cap`.
  - Issued/wanted/used logic: `__ceph_caps_issued`, `__ceph_caps_used`, `__ceph_caps_file_wanted`, `__ceph_caps_wanted`, `__ceph_caps_mds_wanted`.
  - Dirty/flush pipeline: `__ceph_mark_dirty_caps`, `__mark_caps_flushing`, `__prep_cap`, `encode_cap_msg`, `__send_cap`, `ceph_check_caps`, `try_flush_caps`.
  - Snapshot-cap flushing: `__ceph_flush_snaps`, `ceph_flush_snaps`, `__send_flush_snap`, `ceph_remove_capsnap`.
  - Cap acquisition/release for callers: `ceph_try_get_caps`, `__ceph_get_caps`, `ceph_get_caps`, `ceph_put_cap_refs`, `ceph_put_wrbuffer_cap_refs`.
  - Message handlers: `ceph_handle_caps`, `handle_cap_grant`, `handle_cap_flush_ack`, `handle_cap_flushsnap_ack`, `handle_cap_trunc`, `handle_cap_export`, `handle_cap_import`.
  - User-visible sync paths: `ceph_fsync`, `ceph_write_inode`.
- Dependencies visible here: MDS sessions and messages, snap realms, fscrypt fields inside cap messages, pagecache invalidation/fscache invalidation, writeback, unsafe request tracking, delayed work queues, inode dirtying and iversion.
- Integration role: this file is the control plane behind almost every data-path decision in `addr.c`. Data I/O and mmap consume caps/refcounts; this file decides when those caps exist, when they must be flushed, when revokes block callers, and how snapshot metadata is serialized back to the MDS.
- Risks / tricky points:
  - Heavy concurrency: `i_ceph_lock`, multiple MDS session locks, `snap_rwsem`, dirty/flushing lists, wait queues, and delayed work all interact.
  - Two related but distinct cap states matter everywhere: `issued` (what MDS currently allows) vs `implemented` (including not-yet-acknowledged revocations). Many correctness checks depend on the difference.
  - Flush ordering is strict. `flush_tid`, `oldest_flush_tid`, and the cap-flush lists ensure metadata/snapshot flushes are acked in order and that waiters do not observe false completion.
  - Revocation can trigger page invalidation, queued writeback, wakeups, or forced cap release messages depending on dirty/cache state.
  - Message versioning matters: `encode_cap_msg()` writes version 12 and conditionally embeds fscrypt metadata; `ceph_handle_caps()` decodes fields progressively by version.
- Study notes:
  - `ceph_check_caps()` is the central decision function; most higher-level behavior reduces to what it decides to retain, flush, revoke-ack, or request.
  - `try_get_cap_refs()` and `__ceph_get_caps()` explain why writers may wait on cap snaps, max-size growth, stale sessions, or file-lock error state.
  - Snapshot handling is split: dirty page snapshot contexts live in `addr.c`, but snapshot metadata flush and ack lifecycle live here.
  - Fsync semantics are hybrid: file data goes through writeback first, then metadata caps are flushed and unsafe MDS requests are waited out.
