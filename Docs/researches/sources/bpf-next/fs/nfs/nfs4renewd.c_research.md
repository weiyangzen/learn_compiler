# Research: sources/bpf-next/fs/nfs/nfs4renewd.c

Source group: `group-003613-025797349a18`
Grouped report: `Docs/researches/groups/group-003613-025797349a18_research.md`

## `sources/bpf-next/fs/nfs/nfs4renewd.c`
Purpose: lease maintenance worker for one `nfs_client`. It periodically renews NFSv4 state and expires delegations when renewal credentials or callbacks are unavailable.

Important symbols/configuration:
- `nfs4_renew_state()` is the delayed-work entrypoint. It derives `renew_flags` from lease age (`NFS4_RENEW_TIMEOUT`) and delegation presence (`NFS4_RENEW_DELEGATION_CB`), fetches creds via `clp->cl_mvops->state_renewal_ops`, and schedules async renewal with `sched_state_renewal()`.
- `nfs4_schedule_state_renewal()` computes next run at about `2/3` of the lease from `cl_last_renewal`, with a floor of `5 * HZ`; sets `NFS_CS_RENEWD`.
- `nfs4_set_lease_period()` caps server lease to `MAX_LEASE_PERIOD` (1 hour), stores it in jiffies, and also caps RPC reconnect timeout to half the lease.
- `nfs4_kill_renewd()` synchronously cancels the delayed work.

Dependencies/integration:
- Uses `nfs_client` fields (`cl_lease_time`, `cl_last_renewal`, `cl_res_state`, `cl_state`, `cl_rpcclient`, `cl_mvops`).
- Depends on delegation helpers from `delegation.h` and RPC timeout control from SunRPC.
- Feeds the wider recovery/state-manager flow by setting `NFS4CLNT_LEASE_EXPIRED` when renewal is impossible.

Risks:
- Renewal scheduling is jiffies-based and sensitive to stale `cl_last_renewal`.
- If only delegation callback renewal is pending and no cred is found, code expires all delegations instead of expiring the lease; behavior depends heavily on correct `renew_flags`.
- Locking is mixed: schedule path takes `cl_lock`, but renewal path samples lease/renewal state without explicit locking.

Study notes:
- This file is the passive timer front-end; actual protocol work is delegated through `state_renewal_ops`.
- Key state transitions are `NFS_CS_STOP_RENEW`, `NFS4CLNT_LEASE_EXPIRED`, and delegation expiration side effects.
