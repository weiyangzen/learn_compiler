# Research: sources/bpf-next/fs/btrfs/print-tree.c

Source group: `group-003539-f256e520b5e1`
Grouped report: `Docs/researches/groups/group-003539-f256e520b5e1_research.md`

## `sources/bpf-next/fs/btrfs/print-tree.c`
- Purpose: debug/inspection formatter for Btrfs tree blocks. `btrfs_print_leaf()` dumps typed leaf items, and `btrfs_print_tree()` dumps internal nodes and can recursively follow child pointers.
- Important symbols: `root_map` and `btrfs_root_name()` stringify well-known root objectids; `key_type_string()` maps key types to readable names; per-item helpers like `print_extent_item()`, `print_inode_item()`, `print_dir_item()`, `print_file_extent_item()`, `print_chunk()`, and `print_raid_stripe_key()` decode on-disk structures via accessor helpers.
- Dependencies/config: tightly coupled to Btrfs on-disk accessor APIs from `ctree.h`, `accessors.h`, `disk-io.h`, `file-item.h`, `raid-stripe-tree.h`; logging goes through `pr_info`/`btrfs_*`; `print_eb_refs_lock()` is active only under `CONFIG_BTRFS_DEBUG`; `print_extent_owner_ref()` asserts `SIMPLE_QUOTA` incompat mode.
- Integration role: kernel-side diagnostics for tree contents, including newer item kinds such as RAID stripe and remap items. Recursive follow mode uses `read_tree_block()` plus `btrfs_tree_parent_check` to validate child reads before descending.
- Risks: mostly read-only, but correctness depends on item-size validation and type decoding. Some helpers validate minimally (`print_extent_item()` checks base size, `print_uuid_item()` enforces `u64` alignment), while others iterate variable-length payloads without explicit tree-checking here. Recursive `follow` can be expensive and hits `BUG()` on structural mismatches.
- Study notes: useful as a map of Btrfs leaf item layouts actually expected by the kernel; watch the distinction between inline refs inside extent items versus standalone ref items, and between metadata/tree-block extents and file extents.
