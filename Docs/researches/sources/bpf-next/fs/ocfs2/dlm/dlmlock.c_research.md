# Research: sources/bpf-next/fs/ocfs2/dlm/dlmlock.c

Source group: `group-003641-b2288311bf4f`
Grouped report: `Docs/researches/groups/group-003641-b2288311bf4f_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmlock.c`
- Purpose: lock creation/acquisition path, including local-master grant logic, remote request submission, lock object lifetime, and the top-level `dlmlock()` API that also routes convert requests.
- Important symbols:
  - Slab/cache and cookie state: `dlm_lock_cache`, `dlm_cookie_lock`, `dlm_next_cookie`, `dlm_init_lock_cache()`, `dlm_destroy_lock_cache()`, `dlm_get_next_cookie()`.
  - Lock lifetime: `dlm_init_lock()`, `dlm_new_lock()`, `dlm_lock_get()`, `dlm_lock_put()`, `dlm_lock_release()`, `dlm_lock_attach_lockres()`, `dlm_lock_detach_lockres()`.
  - Granting logic: `dlm_can_grant_new_lock()` checks compatibility against `granted` and `converting`; `dlmlock_master()` grants immediately or queues on `blocked`.
  - Remote acquisition: `dlmlock_remote()` stages local blocked-queue state and sends `DLM_CREATE_LOCK_MSG` via `dlm_send_remote_lock_request()`.
  - Network entrypoint: `dlm_create_lock_handler()` reconstructs a remote lock on the master, resolves the target lockres, and runs `dlmlock_master()`.
  - Public API: `dlmlock()` validates args, distinguishes new lock vs `LKM_CONVERT`, acquires/creates the lockres, waits for recovery as needed, dispatches to local/remote create or convert paths, and handles retry on `DLM_RECOVERING` / `DLM_MIGRATING` / `DLM_FORWARD`.
- Dependencies/configuration:
  - Depends on `dlmconvert_*` for conversions, `dlm_get_lock_resource()` for mastering/lookup, transport RPC, recovery waits, AST queueing, and `DLM_LKSB_GET_LVB` flag conventions.
- Integration role: primary caller-facing lock operation entrypoint for OCFS2 DLM. It ties lock object allocation to lockres mastering, transport, recovery, and AST delivery.
- Risks:
  - `dlmlock()` is intentionally complex and mixes create/convert/recovery special cases, especially for the `$RECOVERY` lock.
  - Remote paths mutate local queues before transport; failure unwind must exactly mirror queued state.
  - Cookie generation embeds node number in the top byte and wraps after exhausting the lower 56 bits.
  - Correctness depends on queue membership, inflight lockres refs, and eventual AST/BAST processing elsewhere.
- Study notes:
  - `LKM_VALBLK` on create becomes `LKM_GET_LVB` only for PR/EX-class requests here.
  - For converts, the API enforces stable callback/lksb identity across the original lock and the convert request.
