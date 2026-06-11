# Research: sources/bpf-next/include/linux/nfs_fs_sb.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs_fs_sb.h`
- Purpose: NFS client and server-per-mount core state structures.
- Key symbols: `nfs_client`, `nfs_server`, numerous client/server flag bits, capability bits, session/state-protection fields, mount options, stats and delegation lists.
- Dependencies/integration: shared backbone for superblock state, RPC clients, NFSv4 sessions, migration, pNFS, FSCACHE, localio, and mount option policy.
- Risks/study notes: very stateful and config-conditional; many bitfields are internal-only mount behavior flags, distinct from uapi mount flags; locking expectations are noted only sparsely here.
