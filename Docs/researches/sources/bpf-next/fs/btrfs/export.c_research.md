# Research: sources/bpf-next/fs/btrfs/export.c

Source group: `group-003533-0e77ce9ab021`
Grouped report: `Docs/researches/groups/group-003533-0e77ce9ab021_research.md`

## `sources/bpf-next/fs/btrfs/export.c`
- Purpose: implements exportfs/NFS-style file handle encoding and reverse lookup for Btrfs dentries, including cross-subvolume parent handling.
- Important symbols:
  - File-handle sizing macros: `BTRFS_FID_SIZE_NON_CONNECTABLE`, `BTRFS_FID_SIZE_CONNECTABLE`, `BTRFS_FID_SIZE_CONNECTABLE_ROOT`.
  - Encoding/decoding: `btrfs_encode_fh()`, `btrfs_fh_to_dentry()`, `btrfs_fh_to_parent()`.
  - Lookup helpers: `btrfs_get_dentry()`, `btrfs_get_parent()`, `btrfs_get_name()`.
  - Export vtable: `btrfs_export_ops`.
- Dependencies:
  - Uses `disk-io.h` root lookup via `btrfs_get_fs_root()`.
  - Uses inode/root accessors from `btrfs_inode.h`, tree search APIs (`btrfs_search_slot()`, `btrfs_alloc_path()`), and structure accessors from `accessors.h`.
- Integration role:
  - Bridges VFS export operations with Btrfs-specific inode/root identifiers so exported file handles can resolve across subvolumes.
  - Special-cases the first free objectid (`BTRFS_FIRST_FREE_OBJECTID`) to represent subvolume roots and uses root backrefs instead of normal inode refs.
- Risks:
  - Correctness depends on stable root/inode generations; stale generation returns `-ESTALE`.
  - File-handle decoding is format-sensitive; wrong `fh_len`/`fh_type` returns `NULL`.
  - Parent/name lookup uses low-level tree walking and assumes specific key layouts for inode refs vs root backrefs.
- Study notes:
  - The cross-root case is the main Btrfs-specific wrinkle: a parent may live in a different root, so the file handle may need `parent_root_objectid`.
  - `btrfs_get_parent()` and `btrfs_get_name()` are useful examples of how Btrfs navigates metadata items directly.
