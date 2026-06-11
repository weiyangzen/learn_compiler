# Research: sources/bpf-next/fs/ocfs2/dlm/dlmconvert.c

Source group: `group-003641-b2288311bf4f`
Grouped report: `Docs/researches/groups/group-003641-b2288311bf4f_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmconvert.c`
- Purpose: lock conversion path for OCFS2 DLM, handling both local-master conversions and remote-master RPC conversion requests/replies.
- Important symbols:
  - `dlmconvert_master()` is the public local-master entrypoint. It serializes on `res->spinlock`, sets `DLM_LOCK_RES_IN_PROGRESS`, reserves an AST slot, calls `__dlmconvert_master()`, then handles AST queueing and thread kicking.
  - `__dlmconvert_master()` is the core state machine. It rejects double-convert and non-granted-lock converts, handles LVB semantics (`DLM_LKSB_GET_LVB` / `DLM_LKSB_PUT_LVB`), grants in place for downconverts or compatible upconverts, otherwise moves the lock from `granted` to `converting`.
  - `dlmconvert_remote()` stages local state for a remote conversion, sends `DLM_CONVERT_LOCK_MSG`, and reverts with `dlm_revert_pending_convert()` on failure.
  - `dlm_send_remote_convert_request()` builds `struct dlm_convert_lock`, optionally appends the LVB via `kvec`, and maps transport failures to DLM status, especially `DLM_RECOVERING` on node death.
  - `dlm_convert_lock_handler()` is the master-side network handler that looks up the target `lockres`/lock, applies GET/PUT LVB flags, invokes `__dlmconvert_master()`, and returns a `dlm_status`.
- Dependencies/configuration: depends on DLM queue/list discipline (`granted`, `converting`), AST reservation/release helpers, `o2net_send_message_vec()`, recovery state bits, and network message types defined elsewhere.
- Integration role: this is the convert half of the lock lifecycle, complementing creation/unlock/mastering code. It bridges caller-visible lock mode changes with cluster RPC and local wait/AST machinery.
- Risks:
  - Locking is subtle: comments explicitly note `__dlmconvert_master()` is the only function here requiring `res->spinlock` on entry and returning with it held.
  - Conversion correctness depends on list membership and `convert_type` invariants; any queue corruption becomes denial or recovery churn.
  - Remote failure handling is intentionally optimistic and retries through higher layers; incorrect `convert_pending` handling could strand locks.
- Study notes: track how `LKM_VALBLK`, `LKM_GET_LVB`, and `LKM_PUT_LVB` alter both flags sent over the wire and final LVB copying into `res->lvb`.
