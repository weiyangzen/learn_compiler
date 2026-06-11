# Research: sources/bpf-next/fs/ocfs2/dlm/dlmunlock.c

Source group: `group-003642-44d72cbff43a`
Grouped report: `Docs/researches/groups/group-003642-44d72cbff43a_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmunlock.c`
- Purpose: implements DLM unlock and cancel operations for both local-master and remote-master cases, including list manipulation, LVB propagation, retry behavior during migration/recovery, and unlock AST triggering.
- Important symbols: `dlmunlock_common()` is the core engine shared by `dlmunlock_master()` and `dlmunlock_remote()`. Action bits `DLM_UNLOCK_FREE_LOCK`, `CALL_AST`, `REMOVE_LOCK`, `REGRANT_LOCK`, `CLEAR_CONVERT_TYPE` encode the state transition chosen by `dlm_get_cancel_actions()` or `dlm_get_unlock_actions()`.
- Local vs remote flow: local-master requests mutate queues directly under `res->spinlock`; remote requests set `cancel_pending` or `unlock_pending`, drop locks, and call `dlm_send_remote_unlock_request()` using `DLM_UNLOCK_LOCK_MSG`. On remote host loss, the sender may treat the operation as effectively complete if the owner is already dead.
- Network handler: `dlm_unlock_lock_handler()` validates flags/name length, finds the target `dlm_lock_resource` and `dlm_lock`, copies inbound LVB when allowed, rejects recovering/migrating/not-master cases with `DLM_RECOVERING`/`DLM_MIGRATING`/`DLM_FORWARD`, and then reuses `dlmunlock_master()`.
- Integration with recovery: if unlock races with owner death, `dlmunlock_common()` may observe `unlock_pending` cleared and wait for `DLM_LOCK_RES_RECOVERING` to drop so purge/recovery logic can finish. Helper functions `dlm_commit_pending_unlock()` and `dlm_commit_pending_cancel()` are used by recovery code to finalize operations on behalf of a dead master.
- Public API: `dlmunlock()` validates arguments, resolves `lksb->lockid` and `lockres`, retries on `DLM_RECOVERING`, `DLM_MIGRATING`, `DLM_FORWARD`, and `DLM_NOLOCKMGR` with `msleep(50)`, waits for pending BAST flush before local unlock AST, then kicks the DLM thread and recalculates usage.
- Risks: state is split across queue membership, `convert_type`, pending flags, AST lists, and ownership; the code relies on them staying consistent. Unlock of a lock with pending AST is treated as bad usage. Host-down handling intentionally maps some failures to success, which is correct only because recovery replays the state later. Many invariants are enforced with `BUG_ON()`.
- Study notes: cancel and unlock are separate protocol steps; cancel only applies to `converting`/`blocked`, and a converting lock may need “remove then regrant granted-state” semantics. LVB updates are only valid for EX-mode holders.
