# Research: sources/bpf-next/fs/nfs/nfs4trace.h

Source group: `group-003613-025797349a18`
Grouped report: `Docs/researches/groups/group-003613-025797349a18_research.md`

## `sources/bpf-next/fs/nfs/nfs4trace.h`
Purpose: full tracepoint schema for NFSv4 client behavior, including clientid/session events, state-manager transitions, open/lock/stateid operations, callbacks, pNFS I/O/layout events, flexfiles/block-layout diagnostics, and v4.2 sparse/copy/xattr operations.

Important symbols/configuration:
- Trace system name is `nfs4`.
- Macro helpers translate bitfields/enums into printable text: `show_nfs_fattr_flags`, `show_nfs4_clp_state`, `show_nfs4_state_flags`, `show_nfs4_lock_flags`, `show_delegation_flags`, `show_stateid_type`, `show_pnfs_update_layout_reason`, `show_pr_status`, `show_llseek_mode`.
- Event classes reduce duplication: `DECLARE_EVENT_CLASS(...)` for clientid, XDR, open, lock, inode, callback, read/write/commit, deviceid, etc.
- Session/slot observability: `nfs4_sequence_done`, `nfs4_setup_sequence`, callback sequence events.
- Recovery observability: `nfs4_state_mgr`, `nfs4_state_mgr_failed`, lock reclaim, delegation events.
- Extensive pNFS/flexfiles/block layout coverage and `CONFIG_NFS_V4_2`-guarded v4.2 operations.

Dependencies/integration:
- Pulls in generic trace helpers from SunRPC, VFS, and NFS trace headers.
- Relies on internal NFS structs visible to tracing call sites; hashes session IDs, filehandles, stateids, and device IDs rather than dumping raw protocol payloads.
- Included from `nfs4trace.c` for definition and elsewhere for declarations.

Risks:
- Trace format stability matters for tooling/userspace scripts; field/layout changes are observability-affecting even when functional behavior is unchanged.
- Some fields use hashes rather than raw identifiers, which is good for compactness but can hide collisions.
- Conditional compilation (`CONFIG_NFS_V4_2`, security label support) means event surface varies by build.

Study notes:
- This header is a practical map of what the subsystem authors consider diagnostically important.
- The trace events reveal major runtime concepts: client/session establishment, slot usage, recovery phases, stateid transitions, pNFS layout lifecycle, and offload/copy semantics.
