# Research: sources/bpf-next/fs/ext4/resize.c

Source group: `group-003574-ab1b04de7856`
Grouped report: `Docs/researches/groups/group-003574-ab1b04de7856_research.md`

## `sources/bpf-next/fs/ext4/resize.c`
- Purpose: online filesystem growth, including last-group extension, new block-group / flex-group addition, reserved GDT handling, and conversion to `meta_bg` when descriptor growth outpaces reserved space.
- Key symbols: resize entrypoints `ext4_resize_begin()`, `ext4_resize_end()`, `ext4_group_extend()`, `ext4_group_add()`, `ext4_resize_fs()`; flex-group builder `struct ext4_new_flex_group_data`; metadata staging helpers like `verify_group_input()`, `ext4_alloc_group_tables()`, `setup_new_flex_group_blocks()`, `ext4_add_new_descs()`, `ext4_setup_new_descs()`, and `ext4_update_super()`.
- Dependencies: journaled metadata updates, RCU-managed group descriptor arrays (`ext4_kvfree_array_rcu()`), block/inode bitmap checksum helpers, mballoc groupinfo setup, backup superblock/GDT update logic, and the special resize inode for reserved descriptor blocks.
- Integration role: coordinates all structural on-disk changes needed to make new groups visible safely. It updates bitmaps/tables first, then group descriptors, then superblock counters, and finally backup metadata copies.
- Safety checks/configuration: refuses resize without `CAP_SYS_RESOURCE`, on error-marked filesystems, on backup-superblock mounts, and with `sparse_super2`; trims bigalloc resize targets to cluster boundaries; verifies group layout fields are inside the new group and non-overlapping with GDT or inode tables.
- Risks/study notes: this is transactional but not rollback-friendly, so helpers try to front-load all possible failures before mutating live metadata. RCU descriptor replacement, reserved-GDT bookkeeping, and backup update failures are especially subtle. `ext4_convert_meta_bg()` is a major mode switch that disables `resize_inode` and frees its reserved indirection block once descriptor growth moves to meta block groups.
