# Research: sources/bpf-next/drivers/md/md-cluster.c

Source group: `group-002093-c94e980112c2`
Grouped report: `Docs/researches/groups/group-002093-c94e980112c2_research.md`

## `sources/bpf-next/drivers/md/md-cluster.c`
- Purpose: clustered-MD coordination layer built on DLM. It synchronizes metadata updates, bitmap ownership, node-to-node resync state, and disk add/remove events.
- Important symbols:
  - `struct dlm_lock_resource`: wraps DLM lock state, lock value block (LVB), synchronous waiting, and BAST callback.
  - `struct md_cluster_info`: per-array cluster runtime state, including lock resources, suspend ranges, recv/recovery threads, and state bits.
  - `enum msg_type` and `struct cluster_msg`: wire protocol for inter-node notifications.
  - `lock_comm()/unlock_comm()`, `__sendmsg()`, `recv_daemon()`: core communication path.
  - `recover_bitmaps()`, `gather_all_resync_info()`, `resize_bitmaps()`, `update_size()`: cluster-wide bitmap/recovery orchestration.
- Dependencies:
  - Linux DLM, MD core threads/recovery, bitmap operations from `md-bitmap.h`, and cluster API declarations from `md-cluster.h`.
- Integration role:
  - Registers the `MD_CLUSTER` submodule via `cluster_ops`.
  - Provides `mddev->cluster_ops` behavior used by bitmap code and by MD metadata/resync paths.
  - Owns cluster join/leave, remote resync exclusion, bitmap slot recovery, and distributed metadata update sequencing.
- Risks:
  - Lock ordering is subtle: DLM token/message/ack/no-new-dev locks interact with `recv_mutex`, `wait_event()`, and MD thread wakeups.
  - Slot numbering mixes DLM’s 1-based slots with MD’s 0-based bitmap slots.
  - Partial failures during add/remove/resize/recovery can leave peer-visible state half-updated.
  - Several paths rely on timeouts or cancellation (`WAIT_DLM_LOCK_TIMEOUT`, `NEW_DEV_TIMEOUT`), so recovery from stuck peers matters.
- Study notes:
  - Follow the message protocol first: sender writes `message` LVB, forces `ack` transitions, receiver wakes via `ack_bast()`.
  - Then map bitmap interactions: per-slot lock `bitmap%04d`, `copy_from_slot()`, and `sync_with_cluster()` are the main cross-file touchpoints.
