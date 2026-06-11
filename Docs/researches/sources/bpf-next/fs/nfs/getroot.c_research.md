# Research: sources/bpf-next/fs/nfs/getroot.c

Source group: `group-003610-e19837409175`
Grouped report: `Docs/researches/groups/group-003610-e19837409175_research.md`

## `sources/bpf-next/fs/nfs/getroot.c`
- Purpose: obtain and install the mount root dentry/inode for an NFS superblock after mount negotiation.
- Important symbols:
  `nfs_superblock_set_dummy_root` creates an internal dummy root dentry and removes its alias linkage so later splicing cannot corrupt unmount/shrinker behavior.
  `nfs_get_root` performs `rpc_ops->getroot`, converts the returned filehandle/fattr into an inode with `nfs_fhget`, obtains the actual root dentry, applies LSM mount security, and finalizes `fc->root`.
- Dependencies/configuration: depends on NFS RPC ops, inode instantiation via `nfs_fhget`, and Linux security hooks (`security_d_instantiate`, `security_sb_clone_mnt_opts`, `security_sb_set_mnt_opts`).
- Integration role: sits between mount setup and normal VFS operation; after this succeeds, the superblock has a root and the VFS can attach the mount.
- Risks:
  the dummy-root alias unlinking is subtle but critical; it prevents later alias splicing from violating root assumptions during unmount.
  clone mounts require the new root inode to be a directory with `nfs_dir_operations`; otherwise the code returns `-ESTALE`.
- Study notes: this file is small but security-sensitive. The interaction between `ctx->clone_data.sb`, LSM option cloning, and `NFS_CAP_SECURITY_LABEL` is the main nontrivial path.
