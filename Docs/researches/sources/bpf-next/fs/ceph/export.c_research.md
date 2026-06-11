# Research: sources/bpf-next/fs/ceph/export.c

Source group: `group-003553-fe65cad75877`
Grouped report: `Docs/researches/groups/group-003553-fe65cad75877_research.md`

## `sources/bpf-next/fs/ceph/export.c`
Purpose: NFS/exportfs support for CephFS, including encoding file handles and resolving them back to dentries/parents/names, with explicit handling for snapshots and snapdirs.

Important symbols/configuration:
- File-handle layouts:
  - `struct ceph_nfs_fh`: inode only.
  - `struct ceph_nfs_confh`: inode + parent inode.
  - `struct ceph_nfs_snapfh`: inode + snapid + parent inode + dentry hash.
  - Corresponding `CEPH_FH_*_SIZE` macros.
- Encoding:
  - `ceph_encode_fh()` chooses basic vs parent-aware handles; snapshots delegate to `ceph_encode_snapfh()`.
  - `ceph_encode_snapfh()` stores enough information to resolve snapped dentries, including parent and name hash when available.
- Inode/dentry lookup:
  - `__lookup_inode()` issues `CEPH_MDS_OP_LOOKUPINO` if inode not cached.
  - `ceph_lookup_inode()` rejects unlinked inodes (`i_nlink == 0`).
  - `__fh_to_dentry()` validates link state using `CEPH_CAP_LINK_SHARED`.
  - `__snapfh_to_dentry()` resolves snapshot/snapdir handles, including snapped-parent cases.
- Parent resolution:
  - `__get_parent()` uses `CEPH_MDS_OP_LOOKUPPARENT`.
  - `ceph_get_parent()` special-cases snapped directories and snapdirs.
  - `ceph_fh_to_parent()` falls back from lookup-parent to direct parent inode handle resolution.
- Name resolution:
  - `__get_snap_name()` walks snapshot directory entries via repeated `CEPH_MDS_OP_LSSNAP`.
  - `ceph_get_name()` uses `CEPH_MDS_OP_LOOKUPNAME`, plus fscrypt name translation when directory is encrypted.
- Export hooks: `ceph_export_ops`.

Dependencies:
- exportfs API (`struct export_operations`).
- Ceph MDS lookup operations and reply parsing.
- Dcache alias lookup, link-count semantics, fscrypt filename translation.

Integration role:
- Lets CephFS participate in NFS/exported filesystem workflows where stable-ish file handles and parent/name reconstruction are required.
- Snapshot support is first-class and more complex than normal inode export because path identity depends on snap context and sometimes parent/name hash.

Risks:
- Handle formats are compact and inode-number-centric; correctness depends on server support for `LOOKUPINO`/snapped inode lookup and on preserved parent/hash hints.
- `__snapfh_to_dentry()` explicitly reports `-EOPNOTSUPP` if MDS cannot resolve snapped inode lookup.
- Name reconstruction for snapshots may require iterative snapshot listing and can be expensive.

Study notes:
- The choice of `FILEID_BTRFS_WITH_PARENT` for snapshot handles is notable: exportfs type reuse, not Btrfs semantics.
- Snapshot parent resolution deliberately prefers “snapdir of head inode” simplification over full path fidelity.
