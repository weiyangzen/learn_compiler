# Research: sources/bpf-next/fs/ext4/ext4.h

Source group: `group-003568-3baba52ee95c`
Grouped report: `Docs/researches/groups/group-003568-3baba52ee95c_research.md`

## `sources/bpf-next/fs/ext4/ext4.h`
- Purpose: central ext4 private header. It defines the on-disk ABI (`ext4_super_block`, `ext4_inode`, `ext4_group_desc`, dirents, MMP/orphan records), in-memory state (`ext4_inode_info`, `ext4_sb_info`, allocator/group metadata), feature bits, mount flags, block/inode mapping flags, and a very large share of cross-file inline helpers and function declarations.
- Important symbols/configuration:
  - Allocation and mapping: `ext4_allocation_request`, `ext4_map_blocks`, `EXT4_GET_BLOCKS_*`, `EXT4_MB_HINT_*`, `enum criteria`.
  - Inode/superblock state: `ext4_inode_info`, `ext4_sb_info`, `EXT4_STATE_*`, `EXT4_FLAGS_*`, `EXT4_MOUNT_*`, `EXT4_MOUNT2_*`.
  - On-disk feature bits and helpers: `EXT4_FEATURE_*`, `EXT4_FEATURE_*_FUNCS(...)`, `ext4_feature_set_ok()`.
  - Extent-/dir-related ABI: `EXT4_EXTENTS_FL`, `struct ext4_dir_entry_2`, `ext4_dir_rec_len()`, `ext4_rec_len_{from,to}_disk()`.
  - Timestamp packing: `ext4_encode_extra_time()`, `ext4_decode_extra_time()`, `EXT4_INODE_{GET,SET}_*`.
  - Journaling / fast commit plumbing exposed to the rest of ext4: orphan tracking, journal trigger types, fast-commit queues and locks in `ext4_sb_info`.
- Dependencies:
  - Linux VFS, block, jbd2, quota, fscrypt, fsverity, buffer heads, percpu counters, workqueues, rbtree/xarray, Unicode/encryption configs.
  - Includes local headers `extents_status.h` and `fast_commit.h`, so this file is the namespace hub for nearly every ext4 compilation unit.
- Integration role:
  - Serves as the contract between ext4 subsystems: allocator, extents, inode, directory, resize, page-io, orphan recovery, MMP, verity, sysfs, and journaling.
  - The function prototype block makes subsystem boundaries visible: `balloc.c`, `inode.c`, `extents.c`, `namei.c`, `mballoc.c`, `orphan.c`, `super.c`, etc.
  - The on-disk structs here are ABI-critical: layout, endianness, feature flags, checksum fields, and packing rules must match disk format and userland tooling.
- Risks:
  - Extremely high blast radius: bit definitions, structure layout, or helper semantics here can silently corrupt disk format or mis-handle feature compatibility.
  - Many helpers encode locking assumptions (`i_data_sem`, writepages rwsem, fast commit lock); misuse elsewhere can create races that are hard to detect.
  - Feature-bit and flag dual-representation logic is delicate; `ext4_check_flag_values()` exists specifically to catch drift between bit numbers and on-disk values.
- Study notes:
  - Read this as a map, not linearly. Start with: on-disk structs, feature bits, inode/sb in-memory structs, then mapping/allocation flags.
  - Pay attention to places where the same concept exists in disk + memory + mount-state forms, e.g. inode flags, orphan tracking, checksum seeds, fast commit queues.
  - The header exposes ext4’s compatibility model: compat / ro-compat / incompat bits govern mount behavior and upgrade/downgrade safety.
