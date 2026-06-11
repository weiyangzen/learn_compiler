# Research: sources/bpf-next/fs/ext4/balloc.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/balloc.c`
- Purpose and integration: ext4 block-group arithmetic, bitmap loading/validation, free-space accounting, retry policy, metadata block allocation, and metadata layout helpers.
- Important symbols/config: key helpers include `ext4_get_group_number()`, `ext4_get_group_no_and_offset()`, `ext4_read_block_bitmap_nowait()/wait()/read()`, `ext4_validate_block_bitmap()`, `ext4_has_free_clusters()`, `ext4_claim_free_clusters()`, `ext4_should_retry_alloc()`, `ext4_new_meta_blocks()`, `ext4_count_free_clusters()`, `ext4_bg_has_super()`, `ext4_bg_num_gdb()`, `ext4_num_base_meta_blocks()`, and `ext4_inode_to_goal_block()`. It depends on checksums, group descriptors, journaling state, quotas, mballoc, and mount options.
- Risks and study notes: correctness hinges on many layout feature combinations: `sparse_super`, `sparse_super2`, `meta_bg`, `flex_bg`, cluster-vs-block math, and uninitialized bitmaps. The bitmap-read path has both I/O and validation state machines, including checksum verification and corruption marking, so it is a central integrity boundary.
