# Research: sources/bpf-next/fs/nfs_common/grace.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs_common/grace.c`
- Purpose: Shared grace-period bookkeeping for lockd and NFSv4 across network namespaces.
- Important symbols/configuration: `locks_start_grace`, `locks_end_grace`, `locks_in_grace`, and `opens_in_grace` manipulate/query the per-net `grace_list`; `grace_net_ops` registers a pernet list-head slot under `grace_net_id`.
- Dependencies/integration: Consumed by lock managers and NFSD layout code; uses a global `grace_lock` plus per-net storage via `net_generic`.
- Risks/study notes: `opens_in_grace` is stricter than general lock grace only when a `lock_manager` sets `block_opens`. The list discipline assumes callers safely pair start/end even across repeated calls.
