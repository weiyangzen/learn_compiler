# Research: sources/bpf-next/fs/nfs/nfs4_fs.h

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs4_fs.h`
Purpose: central NFSv4 header for client state, minor-version configuration, procedure declarations, stateid helpers, and optional NFSv4.2 xattr-cache interfaces.

Important symbols/configuration:
- Minor-version bounds are compile-time gated by `CONFIG_NFS_V4_0` and `CONFIG_NFS_V4_2` via `NFS4_MIN_MINOR_VERSION` and `NFS4_MAX_MINOR_VERSION`.
- Core state structures: `nfs4_state_owner`, `nfs4_state`, `nfs4_lock_state`, `nfs4_exception`.
- Dispatch/vtable types: `nfs4_minor_version_ops`, `nfs4_sequence_slot_ops`, recovery/maintenance/migration ops.
- Inline stateid helpers: `nfs4_stateid_copy`, `match`, `match_other`, `is_newer`, `is_next`, `seqid_inc`.
- Conditional `CONFIG_NFS_V4_2` exports for xattr cache init/teardown and overhead constants.

Dependencies:
- Linux VFS/RPC types plus many NFS internal structs only forward-declared here.
- Used by essentially every NFSv4 source file in this subset.

Integration role: this header is the shared contract for the NFSv4 client implementation. `nfs42proc.c`, `nfs4client.c`, `nfs4file.c`, and idmapping all depend on its state model and exported helpers.

Risks:
- Many invariants are only implicit in field names/comments, especially around open/lock state, recovery flags, and retry semantics.
- Feature guards change API surface; callers must compile cleanly with or without `CONFIG_NFS_V4_2`.
- Inline stateid comparison helpers encode protocol sequencing assumptions; misuse can cause stale/bad-stateid handling bugs.

Study notes: use this as the map before reading implementation files. The `nfs4_exception` and `nfs4_state` definitions explain most retry and stateid flows elsewhere.
