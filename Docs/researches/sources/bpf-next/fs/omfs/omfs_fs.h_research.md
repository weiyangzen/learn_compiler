# Research: sources/bpf-next/fs/omfs/omfs_fs.h

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/omfs/omfs_fs.h`
- Purpose: OMFS on-disk ABI definitions and layout constants.
- Important symbols/configuration: magic values (`OMFS_MAGIC`, `OMFS_IMAGIC`), inode/type tags, layout offsets (`OMFS_DIR_START`, `OMFS_EXTENT_START`, `OMFS_EXTENT_CONT`), and size limits (`OMFS_MAX_BLOCK_SIZE`, `OMFS_MAX_CLUSTER_SIZE`, `OMFS_MAX_BLOCKS`).
- On-disk structs: `omfs_super_block`, `omfs_root_block`, `omfs_header`, `omfs_inode`, `omfs_extent_entry`, and `omfs_extent`.
- Integration role: this header defines the binary layout consumed directly by `inode.c`, `dir.c`, and `file.c`; endian conversion correctness depends on these exact field types and offsets.
- Risks: the filesystem code reads/writes these structs by casting raw block buffers, so alignment, endianness, and bound checks are critical; several fixed offsets imply tight coupling to legacy disk format.
- Study notes: `omfs_header` checksum/XOR fields are the integrity anchor for most metadata. The flexible-array `omfs_extent.e_entry[]` underlies the extent-table parsing logic in `file.c`.
