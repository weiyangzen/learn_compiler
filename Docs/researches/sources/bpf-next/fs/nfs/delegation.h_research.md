# Research: sources/bpf-next/fs/nfs/delegation.h

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/delegation.h`
- Purpose: public delegation API and data structure definitions for NFSv4 delegation support.
- Important symbols: `struct nfs_delegation` fields (`stateid`, `type`, `pagemod_limit`, `change_attr`, `flags`, `refcount`, `entry`, `hash`); flag enum entries such as `NFS_DELEGATION_NEED_RECLAIM`, `NFS_DELEGATION_RETURNING`, and `NFS_DELEGATION_DELEGTIME`; exported helpers for return/reclaim/query paths.
- Dependencies: only active when `CONFIG_NFS_V4` is enabled for the main delegation struct/API; always-available inline wrappers route generic delegation checks through `NFS_PROTO(inode)->have_delegation`.
- Integration role: this header is the contract between delegation internals and the rest of the NFS client, including attribute-cache logic, close/writeback decisions, and recovery code.
- Risks: callers of the inline wrappers depend on protocol ops being correctly populated; many APIs return borrowed vs refcounted state differently, so misuse can easily become a lifetime bug.
- Study notes: `NFS_DELEGATION_FLAG_TIME` is a consumer-facing flag for “delegated timestamps” checks, distinct from the internal bit positions in `struct nfs_delegation.flags`.
