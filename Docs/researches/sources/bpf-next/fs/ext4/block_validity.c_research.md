# Research: sources/bpf-next/fs/ext4/block_validity.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/block_validity.c`
- Purpose and integration: maintains an rbtree of filesystem “system zones” (metadata blocks and reserved inode extents) to prevent them from being reused as normal file data.
- Important symbols/config: `ext4_setup_system_zone()` builds the tree from per-group metadata plus journal inode extents; `ext4_release_system_zone()` swaps it out under RCU; `ext4_sb_block_valid()` / `ext4_inode_block_valid()` query overlaps; `ext4_check_blockref()` validates block references. Internally it uses `struct ext4_system_zone`, `add_system_zone()`, `ext4_protect_reserved_inode()`, and RCU-managed `struct ext4_system_blocks`.
- Risks and study notes: overlap detection is corruption-sensitive and can return `-EFSCORRUPTED`. The concurrency model matters: writers rebuild and replace the tree, readers traverse under RCU, so this is worth studying with remount/block_validity option changes in mind.
