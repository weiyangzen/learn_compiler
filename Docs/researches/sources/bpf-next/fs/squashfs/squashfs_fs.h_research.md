# Research: sources/bpf-next/fs/squashfs/squashfs_fs.h

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/squashfs_fs.h`
- Purpose: on-disk format definitions, constants, and helper macros.
- Important symbols: filesystem version and limits, compression IDs, compressed/uncompressed bit macros, inode/fragment/lookup/xattr table arithmetic, on-disk structs (`squashfs_super_block`, inode variants, dir structs, fragment/xattr structs), `squashfs_block_size()`.
- Dependencies: endian helpers and generic kernel integer types.
- Integration role: this is the SquashFS ABI contract every parser in the directory consumes.
- Risks: many arithmetic helpers assume exact table layout; `squashfs_block_size()` rejects sizes with upper bits set, serving as a corruption check.
- Study notes: several “table of metadata block pointers” formats share the same pattern: a small uncompressed index table points at compressed metadata blocks.
