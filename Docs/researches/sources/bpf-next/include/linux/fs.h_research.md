# Research: sources/bpf-next/include/linux/fs.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/fs.h`
- Purpose: core VFS header defining major filesystem objects, flags, locking helpers, inode/file/address-space APIs, VFS entry points, and large amounts of common inline behavior.
- Important symbols/config:
  - Access/mode/attribute flags: `MAY_*`, `FMODE_*`, `ATTR_*`, many inode/file flags.
  - Central structs: `iattr`, `kiocb`, `address_space_operations`, `address_space`, `inode`, `file_ra_state`, `file`, `file_operations`, `inode_operations`, `file_system_type`, `renamedata`, `offset_ctx`.
  - Locking/state helpers for `i_rwsem`, `invalidate_lock`, `i_mmap_rwsem`, inode state bit management, `i_size_read/write`, direct-I/O counters, writable-mapping accounting.
  - VFS API surface: create/link/unlink/rename, open helpers, `vfs_read/write`, mmap dispatch, fsync/remap/copy-range, truncate/fallocate, permission/setattr/getattr, directory iteration helpers, inode lifecycle/lookup, generic file helpers, superblock registration/shutdown.
  - Config-sensitive behavior appears throughout: ACLs, OF, DAX, compat, unicode, freezer-like write protection, idmapped mount support, multigrain timestamps, block I/O.
- Dependencies: effectively the entire VFS/MM/credentials/mounting ecosystem plus arch byteorder.
- Integration role: this is the main contract between filesystem implementations, generic VFS code, and many drivers exposing file semantics.
- Risks: this header encodes many subtle invariants:
  - lock ordering around inode/address-space state;
  - idmapped mount translations via `vfsuid`/`vfsgid`;
  - `file_operations` mmap hooks are mutually exclusive (`mmap` vs `mmap_prepare`);
  - writable/executable exclusion via `i_writecount`;
  - timestamp, dirty-state, and lazytime/multigrain interactions;
  - many helpers assume specific calling context (RCU, write freeze held, inode hashed, etc.).
- Study notes: treat it as a reference map, not a linear read. For study, segment it into: object definitions, flag spaces, locking helpers, lifecycle/reference helpers, VFS syscall-facing helpers, and generic filesystem utilities.
