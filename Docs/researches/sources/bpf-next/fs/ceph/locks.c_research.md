# Research: sources/bpf-next/fs/ceph/locks.c

Source group: `group-003554-2658e4007fdb`
Grouped report: `Docs/researches/groups/group-003554-2658e4007fdb_research.md`

## `sources/bpf-next/fs/ceph/locks.c`
- Purpose: CephFS distributed file-lock bridge. It converts VFS/POSIX/flock operations into MDS requests, mirrors successful locks into local VFS lock state, and serializes lock state for export.
- Important symbols:
  - Init and owner encoding: `ceph_flock_init`, `secure_addr`, `lock_secret`.
  - File lock lifecycle hooks: `ceph_fl_copy_lock`, `ceph_fl_release_lock`, `ceph_fl_lock_ops`.
  - Remote lock RPC: `ceph_lock_message`, `ceph_lock_wait_for_completion`.
  - User-visible entry points: `ceph_lock` for POSIX locks, `ceph_flock` for flock locks.
  - Serialization helpers: `ceph_count_locks`, `ceph_encode_locks_to_buffer`, `ceph_locks_to_pagelist`, `lock_to_ceph_filelock`.
- Configuration and protocol-relevant behavior:
  - Lock owner is obfuscated with a boot-random `lock_secret` and marked by setting bit 63 so MDS treats owner as globally identifying.
  - `CEPH_MDS_OP_SETFILELOCK` / `GETFILELOCK` are the protocol operations; waiting lock requests can be interrupted and translated into unlock/intr messages.
- Dependencies:
  - Uses Linux `file_lock` / inode lock contexts, Ceph MDS request APIs, Ceph pagelists, and inode-private error state `CEPH_I_ERROR_FILELOCK`.
- Integration role:
  - Centralizes distributed lock semantics: server lock acquisition first, then local VFS lock installation, with rollback if local deadlock detection fails.
  - Lock encoding helpers likely support cap/session recovery or state replay paths by packaging current local locks into Ceph protocol format.
- Risks:
  - Interrupt handling is subtle: `ceph_lock_wait_for_completion` races with reply processing and uses `r_fill_mutex` plus an interrupt-unlock request to reconcile state.
  - Local and remote lock states must stay aligned; failures after remote success trigger explicit undo RPCs.
  - `try_unlock_file`’s return convention is non-obvious (`0`, `1`, or error) and easy to misuse when auditing callers.
- Study notes:
  - Start with `ceph_lock` and `ceph_flock`; they show the policy difference between POSIX and flock integration.
  - Then read `ceph_lock_message` to see the exact Ceph wire fields derived from VFS lock state.
