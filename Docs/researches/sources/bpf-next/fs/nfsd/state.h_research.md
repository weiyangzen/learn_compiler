# Research: sources/bpf-next/fs/nfsd/state.h

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/state.h`
- Purpose: primary type/ABI header for NFSv4 state management. It defines client IDs, state IDs, callbacks, sessions, delegations, open/lock owners, replay caches, layout state, blocked locks, and public state-management entrypoints.
- Important symbols: `stateid_t`, `struct nfs4_stid`, `struct nfs4_client`, `struct nfs4_delegation`, `struct nfs4_session`, `struct nfs4_ol_stateid`, `struct nfs4_layout_stateid`, `struct nfs4_replay`, and callback wrapper `struct nfsd4_callback`.
- Data model: nearly every long-lived v4 object is refcounted and linked into per-client/per-file lists or IDRs/XArrays. Comments describe lifetime rules in detail, especially for delegations, sessions, replay buffers, and courtesy/expirable clients.
- Integration role: consumed across `nfsctl.c`, `nfssvc.c`, pNFS code, and v4 compound/state implementations. Exposed APIs include stateid lookup/preprocessing, reclaim tracking, callback scheduling, revocation/copy cancellation, and grace-period management.
- Configuration: `CONFIG_NFSD_V4` controls the real state/callback APIs; pNFS-related members and helpers are additionally guarded by `CONFIG_NFSD_PNFS` or layout-specific configs like `CONFIG_NFSD_SCSILAYOUT`.
- Risks: this is concurrency-dense. Multiple locks protect different state classes (`cl_lock`, `deleg_lock`, `ls_lock`, `st_mutex`), and comments explicitly document which protects which fields. Replay buffer sizing (`NFSD4_REPLAY_ISIZE`) is a notable memory/behavior tradeoff.
- Study notes: treat this as the schema for all v4 stateful behavior. The comments are unusually valuable: they explain reference ownership, failure/replay expectations, and why certain limits exist.
