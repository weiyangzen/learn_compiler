# Research: sources/bpf-next/fs/overlayfs/ovl_entry.h

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/ovl_entry.h`
Purpose: defines the core private data structures stored in overlay superblocks, dentries, inodes, layers, and lower stacks.

- Important symbols:
  - `struct ovl_config` stores parsed mount options: layer paths plus booleans/modes for permissions, redirect, index, uuid, nfs_export, xino, metacopy, userxattr, fsync.
  - `struct ovl_sb` models unique underlying superblocks with pseudo-dev and `bad_uuid` tracking.
  - `struct ovl_layer` models each upper/lower/data layer, including cloned mount, trap inode, fsid, and xwhiteout presence.
  - `struct ovl_path` pairs a layer with a dentry.
  - `struct ovl_entry` is the variable-sized lower stack attached to overlay dentries/inodes.
  - `struct ovl_fs` is the superblock-private global state: layers, workdirs, feature flags, whiteout cache, xino state, casefold mode, creator creds.
  - `struct ovl_inode` stores per-inode overlay metadata: dir cache or lowerdata redirect, redirect string, versioning, flags, upper alias, lower stack pointer, mutex.
- Dependencies:
  - Used by nearly every overlayfs source file through `overlayfs.h`.
  - Relies on kernel dentry/inode/mount types and flexible-array helpers.
- Integration role:
  - These structs are the backbone of overlayfs runtime identity. Lookup populates them, readdir consults them, and mount setup initializes the global `ovl_fs`.
- Risks:
  - `struct ovl_entry`/`struct ovl_inode` have concurrency-sensitive fields (`__upperdentry`, lowerdata publication, `version`, `flags`).
  - `ovl_free_fs()` relies on layout comments such as `mnt` being first in `struct ovl_layer`.
  - Unioned storage in `struct ovl_inode` means dir/file code paths must not cross.
- Study notes:
  - Understand `ovl_fs` first, then `ovl_layer`, then `ovl_entry`; most control flow moves through that hierarchy.
  - `OVL_FS()`, `OVL_I()`, `OVL_E()` are the main access macros used throughout the subsystem.
  - `numlayer`, `numdatalayer`, and `numfs` are distinct and matter for xino, redirects, and lowerdata behavior.
