# Research: sources/bpf-next/fs/ext4/verity.c

Source group: `group-003575-08b60fa3bad0`
Grouped report: `Docs/researches/groups/group-003575-08b60fa3bad0_research.md`

## `sources/bpf-next/fs/ext4/verity.c`
- Purpose: ext4 implementation of `fsverity_operations`, storing fs-verity Merkle tree data and descriptor past EOF rather than in xattrs.
- Important symbols/configuration:
  - Layout helpers:
    - `ext4_verity_metadata_pos()` starts verity metadata at the next 64 KiB boundary after `i_size`.
    - `ext4_write_verity_descriptor()` writes descriptor after the Merkle tree, with descriptor size stored in the last 4 bytes of the last allocated filesystem block.
    - `ext4_get_verity_descriptor_location()` locates the descriptor by inspecting the last extent and reading that trailing size field.
  - IO helpers bypass normal file read/write rules:
    - `pagecache_read()` reads beyond `i_size` via folios.
    - `pagecache_write()` writes through `a_ops->write_begin/write_end()` because the file is readonly to userspace.
  - Enablement lifecycle:
    - `ext4_begin_enable_verity()` validates inode state, attaches jbd2/quota state, converts inline data, requires extents, truncates past-EOF blocks, and adds the inode to the orphan list while marking `EXT4_STATE_VERITY_IN_PROGRESS`.
    - `ext4_end_enable_verity()` writes descriptor, flushes pages, persists `EXT4_INODE_VERITY`, removes orphan state, or cleans up on failure.
  - Exported ops table: `ext4_verityops`.
- Dependencies/integration:
  - Depends on extents, orphan tracking, journaling, quota init, inline-data conversion, pagecache/folio helpers, and generic fs-verity helpers.
  - Mounted in `super.c` via `sb->s_vop = &ext4_verityops` when `CONFIG_FS_VERITY` is enabled.
- Integration role:
  - Bridges fs-verity’s generic enable/read APIs to an ext4-specific on-disk metadata placement strategy that works with encryption and large descriptors.
  - Uses orphan handling as crash-safety scaffolding while verity metadata is being appended beyond EOF.
- Risks:
  - The design relies on ext4 internals tolerating hidden blocks beyond `i_size`; ordering is critical, especially writing pages before clearing `EXT4_STATE_VERITY_IN_PROGRESS`.
  - Only extent-based files are supported; DAX and non-extent files are rejected.
  - Descriptor discovery trusts the last allocated extent and trailing size field; corruption here yields `-EFSCORRUPTED`.
- Study notes:
  - Read enable flow in order: `ext4_begin_enable_verity()` -> generic fs-verity writes via `write_merkle_tree_block` -> `ext4_end_enable_verity()`.
  - The file comments explain the storage rationale well: encryption compatibility and avoiding large xattr dependence are the key drivers.
