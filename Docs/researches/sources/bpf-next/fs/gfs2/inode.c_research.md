# Research: sources/bpf-next/fs/gfs2/inode.c

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/inode.c`
- Purpose: inode lifecycle and namespace operations for GFS2: inode lookup/instantiation, create/link/unlink/rename, symlink resolution, permission and setattr/getattr handling, fiemap/seek helpers, and inode-operation table setup.
- Important symbols: `gfs2_inode_lookup`, `gfs2_lookup_by_inum`, `gfs2_lookupi`, `gfs2_create_inode`, `gfs2_link`, `gfs2_unlink`, `gfs2_rename`, `gfs2_exchange`, `gfs2_permission`, `gfs2_setattr`, `gfs2_getattr`, `gfs2_fiemap`, `gfs2_seek_data`, `gfs2_seek_hole`, `gfs2_update_time`, and inode op tables `gfs2_file_iops`, `gfs2_dir_iops`, `gfs2_symlink_iops`.
- Dependencies: ties together glock management, directory search/update helpers, xattrs/ACL/security initialization, quota and rgrp reservation, transactions, iomap fiemap/seek, and file-operation tables declared in `file.c`/`inode.h`.
- Integration role: this is the VFS inode layer above glocks and below directory/block helpers. It decides when to instantiate from disk, when to acquire iopen vs inode glocks, how to create/tear down dinodes, and how namespace mutations are serialized across multiple glocks and resource groups.
- Risks: namespace mutation paths are complex and failure-heavy. `gfs2_create_inode()` has multi-stage rollback across dinode allocation, glock creation, xattr block setup, security xattrs, directory insertion, and inode cache insertion. `rename`/`exchange` use async multi-glock acquisition and retry on `-ESTALE`, which is subtle but deadlock-avoidant.
- Study notes: `gfs2_inode_lookup()` is the best entry point for understanding inode instantiation protocol: VFS inode cache, inode glock, iopen glock, optional block-type verification, `GLF_INSTANTIATE_NEEDED`, and `glock_set_object()`. Then study `gfs2_create_inode()` as the write-side mirror.
