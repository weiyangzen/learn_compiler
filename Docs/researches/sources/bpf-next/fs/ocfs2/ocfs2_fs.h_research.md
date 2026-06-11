# Research: sources/bpf-next/fs/ocfs2/ocfs2_fs.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/ocfs2_fs.h`
Purpose: authoritative OCFS2 on-disk format definition: superblock, inode, extent, directory, xattr, quota, refcount, system-file naming, feature bits, and binary-layout helpers.

Important symbols/configuration:
- Filesystem version and placement constants: `OCFS2_SUPER_BLOCK_BLKNO`, block/cluster size bounds.
- Feature-bit definitions: compat, incompat, ro-compat flags, including inline data, xattr, indexed dirs, refcount tree, clusterinfo, append-DIO.
- Inode flags: `OCFS2_ORPHANED_FL`, `OCFS2_DIO_ORPHANED_FL`, `OCFS2_VALID_FL`, system-file flags.
- Key disk ABI structs: `struct ocfs2_dinode`, `ocfs2_super_block`, `ocfs2_extent_rec/list`, `ocfs2_group_desc`, `ocfs2_dir_entry`, `ocfs2_dx_root_block`, `ocfs2_xattr_block`, quota structs, `ocfs2_refcount_block`.
- `ocfs2_system_inodes[]` names all global and per-slot system files, including `ORPHAN_DIR_SYSTEM_INODE`.
- Inline size calculators like `ocfs2_fast_symlink_chars()`, `ocfs2_max_inline_data_with_xattr()`, `ocfs2_extent_recs_per_inode()`, `ocfs2_group_bitmap_size()`.

Dependencies:
- Includes `linux/magic.h`; kernel branch adds helpers using `struct super_block` and layout macros.
- Consumed by both runtime code and any tooling that needs exact on-disk format knowledge.

Integration role:
- `namei.c` relies on this header for inode flag semantics, link-count storage shape, directory entry size rules, orphan slot fields, and symlink inline capacity.
- Exposes the ABI that journaling and allocation code mutate.

Risks:
- This is disk ABI: field order, endianness, and offsets are immutable compatibility points.
- The `#ifdef __KERNEL__` / userspace helper split must remain semantically aligned.
- There is a visible bug risk in the non-kernel `ocfs2_group_bitmap_size(int blocksize, ...)` helper referencing `sb->s_blocksize`; that branch appears inconsistent with its signature.

Study notes:
- For namespace/orphan logic, study `struct ocfs2_dinode` fields `i_links_count[_hi]`, `i_flags`, `i_orphaned_slot`, `i_dio_orphaned_slot`, `id2.i_symlink`.
- The system-inode table is the key to understanding how orphan directories are located by slot.
