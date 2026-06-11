# Research: sources/bpf-next/fs/btrfs/tree-checker.h

Source group: `group-003546-704a522cb676`
Grouped report: `Docs/researches/groups/group-003546-704a522cb676_research.md`

## `sources/bpf-next/fs/btrfs/tree-checker.h`

- Purpose: interface for the tree-checker subsystem, including parent-check metadata, public status codes, chunk validation API, and leaf/node validation entry points.
- Important symbols/configuration: `struct btrfs_tree_parent_check` packages expected owner, transid, first key, and level for caller-supplied parent/child verification; `enum btrfs_tree_block_status` enumerates machine-readable validation failures; `BTRFS_BLOCK_GROUP_VALID` defines the accepted flag mask used by chunk/block-group validation; declarations export both status-returning internals (`__btrfs_check_leaf/node`) and errno-returning wrappers.
- Dependencies/integration: references kernel Btrfs format types from `uapi/linux/btrfs_tree.h` and is shared by kernel code and, per comment, `btrfs-progs`.
- Risks/study notes: the split between status enums and `-EUCLEAN` wrappers is useful for tooling and tests; `btrfs_tree_parent_check` intentionally allows selective skipping (`owner_root == 0`, `has_first_key == false`), so callers must choose strictness deliberately.
