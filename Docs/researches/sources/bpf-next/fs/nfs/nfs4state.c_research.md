# Research: sources/bpf-next/fs/nfs/nfs4state.c

Source group: `group-003613-025797349a18`
Grouped report: `Docs/researches/groups/group-003613-025797349a18_research.md`

## `sources/bpf-next/fs/nfs/nfs4state.c`
Purpose: core NFSv4 client-side state engine. It manages clientid/session establishment, open/lock owner tracking, sequence IDs, lease recovery, migration, and the asynchronous state-manager thread.

Important symbols/configuration:
- Canonical stateids: `zero_stateid`, `invalid_stateid`, `current_stateid`.
- Lease/clientid init: `nfs4_setup_state_renewal()`, `nfs4_init_clientid()`, `nfs41_init_clientid()`, `nfs4_get_clid_cred()`, `nfs4_get_renew_cred()`.
- Slot/session drain control for recovery: `nfs4_drain_slot_tbl()`, `nfs4_begin_drain_session()`, `nfs4_end_drain_session()`.
- State-owner/open-state lifecycle: `nfs4_get_state_owner()`, `nfs4_put_state_owner()`, `nfs4_get_open_state()`, `nfs4_put_open_state()`, `__nfs4_close()`.
- Lock-state lifecycle: `nfs4_get_lock_state()`, `nfs4_put_lock_state()`, `nfs4_set_lock_state()`, `nfs4_copy_lock_stateid()`.
- Seqid serialization: `nfs_alloc_seqid()`, `nfs_wait_on_sequence()`, `nfs_increment_open_seqid()`, `nfs_increment_lock_seqid()`.
- Recovery orchestration: `nfs4_schedule_state_manager()`, `nfs4_state_manager()`, `nfs4_run_state_manager()`.
- Recovery subflows: reclaim reboot/nograce, session reset, bind-conn-to-session, migration, lease-moved handling, delegation expiry, recall/layout return paths.

Dependencies/integration:
- Central integrator across `delegation.h`, `callback.h`, `nfs4session.h`, `pnfs.h`, transport/session RPC ops via `cl_mvops`, tracepoints in `nfs4trace.h`, and per-server owner trees/LRUs.
- Uses kernel primitives heavily: RCU, spinlocks, seqlocks, waitqueues, completions, kthreads, work/state bits, `memalloc_nofs_save()`.
- Recovery ops are protocol-version pluggable through `cl_mvops->{reboot_recovery_ops,nograce_recovery_ops,state_renewal_ops}`.

Risks:
- Very stateful bit-driven design; correctness depends on many flags across `cl_state`, `cl_res_state`, owner flags, state flags, and lock flags.
- Many paths drop/reacquire locks and restart list walks; easy area for lifetime/refcount bugs.
- Recovery handles NFS errors by mapping them into local state transitions; missing a case can stall or loop recovery.
- Session draining before reclaim/reset is critical; failure to respect it risks SEQUENCE/slot races with in-flight RPCs.
- Referral to `GFP_NOFS` in the state manager reflects deadlock sensitivity under reclaim/writeback.

Study notes:
- This is the controlling file for NFSv4 client resilience. Read it as a state machine, not as independent helpers.
- Useful high-level order in `nfs4_state_manager()`: purge -> re-establish lease -> reset session -> bind connection -> check lease -> migration -> reclaim reboot -> delegation expiry -> reclaim nograce -> recall/layout cleanup.
- Open/lock owner caching is deliberate for v4.0 seqid/open-confirm behavior, not just an optimization.
