# Research: sources/bpf-next/fs/overlayfs/overlayfs.h

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/overlayfs.h`
Purpose: central internal header defining overlayfs enums, on-disk formats, helper wrappers around VFS operations, and cross-file function contracts.

- Important symbols/config:
  - Enums for xattrs (`enum ovl_xattr`), inode flags (`OVL_IMPURE`, `OVL_UPPERDATA`, `OVL_HAS_DIGEST`), entry flags, redirect/uuid/xino/verity/fsync modes.
  - On-disk ABI structs:
    - `struct ovl_fb` and `struct ovl_fh` define overlay file-handle wire format.
    - `struct ovl_metacopy` defines metacopy xattr layout including optional fs-verity digest.
  - Inline config helpers such as `ovl_redirect_follow()`, `ovl_origin_uuid()`, `ovl_force_readonly()`, `ovl_allow_offline_changes()`, `ovl_same_fs()`, `ovl_same_dev()`.
  - VFS wrapper helpers (`ovl_do_create`, `ovl_do_rename`, `ovl_do_getxattr`, `ovl_setxattr`, etc.) consistently apply upper mount idmaps and debug tracing.
  - `struct ovl_inode_params` is the constructor payload for `ovl_get_inode()`.
- Dependencies:
  - Includes Linux VFS/xattr/ACL/fsverity headers and `ovl_entry.h`.
  - Exposes declarations implemented across `namei.c`, `readdir.c`, `util.c`, `copy_up.c`, `super.c`, `xattrs.c`, etc.
- Integration role:
  - This is the internal contract surface of overlayfs. It ties together mount parsing, lookup, copy-up, export, xattr handling, and inode lifecycle with shared enums and helper semantics.
- Risks:
  - File-handle and metacopy structs are ABI-like on-disk formats; changes would impact interoperability and backward compatibility.
  - Many inline helpers encode policy assumptions; subtle changes here would fan out widely across the subsystem.
  - Wrapper functions implicitly depend on correct upper/lower selection and mount idmapping.
- Study notes:
  - Use this header as a map of subsystem boundaries.
  - The mode enums and inline predicates explain most feature gating seen in the `.c` files.
  - The distinction between `UPPER`, `MERGE`, and `ORIGIN` path types is foundational for understanding lookup and readdir behavior.
