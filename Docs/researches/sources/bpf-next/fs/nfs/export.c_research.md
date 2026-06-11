# Research: sources/bpf-next/fs/nfs/export.c

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/export.c`
- Purpose: NFS exportfs bridge. It encodes NFS file handles for export, reconstructs dentries from exported handles, and looks up parent dentries.
- Important symbols: `nfs_export_ops`, `nfs_encode_fh()`, `nfs_fh_to_dentry()`, `nfs_get_parent()`, helper `nfs_exp_embedfh()`.
- Filehandle format: stores fileid high/low, inode type, and an embedded server filehandle in a raw `fid` payload. `nfs_encode_fh()` computes XDR-sized length and returns `FILEID_INVALID` when the caller buffer is too short.
- Lookup path: `nfs_fh_to_dentry()` validates embedded length/type, seeds a minimal `nfs_fattr` with fileid/type, tries inode cache lookup (`nfs_ilookup()`), and otherwise issues server `getattr` before `nfs_fhget()` and `d_obtain_alias()`.
- Parent resolution: `nfs_get_parent()` uses the server `lookupp` RPC op, then instantiates the parent inode from returned fh/fattr.
- Dependencies/integration: plugs into VFS export operations, uses NFS fh/fattr helpers and server RPC ops, and sets export flags like `EXPORT_OP_REMOTE_FS`, `EXPORT_OP_CLOSE_BEFORE_UNLINK`, and `EXPORT_OP_NOLOCKS`.
- Risks/study notes: subtree checking is explicitly disabled; the filehandle layout is tightly coupled to embedded `nfs_fh` sizing and XDR length calculations.
