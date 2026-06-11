# Research: sources/bpf-next/fs/btrfs/export.h

Source group: `group-003533-0e77ce9ab021`
Grouped report: `Docs/researches/groups/group-003533-0e77ce9ab021_research.md`

## `sources/bpf-next/fs/btrfs/export.h`
- Purpose: header for Btrfs exportfs support.
- Important symbols:
  - `struct btrfs_fid` packed on-disk/in-handle layout: objectid/root/generation plus optional parent objectid/generation/parent root.
  - `btrfs_export_ops`, `btrfs_get_dentry()`, `btrfs_get_parent()`.
- Dependencies:
  - Depends on `linux/exportfs.h` and VFS `dentry`/`super_block` types.
- Integration role:
  - Defines the exact file-handle payload format that `export.c` populates and decodes.
- Risks:
  - `__attribute__((packed))` makes layout explicit; any field/order change is ABI-sensitive for file handles.
- Study notes:
  - This header is effectively the ABI contract for exported Btrfs file handles visible to VFS/exportfs consumers.
