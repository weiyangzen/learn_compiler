# Research: sources/bpf-next/fs/btrfs/print-tree.h

Source group: `group-003539-f256e520b5e1`
Grouped report: `Docs/researches/groups/group-003539-f256e520b5e1_research.md`

## `sources/bpf-next/fs/btrfs/print-tree.h`
- Purpose: small public interface for the tree-printing helpers.
- Important symbols: `BTRFS_ROOT_NAME_BUF_LEN` sizes caller-provided storage for `btrfs_root_name()`; exported APIs are `btrfs_print_leaf()`, `btrfs_print_tree()`, and `btrfs_root_name()`.
- Dependencies/config: only forward-declares `struct extent_buffer` and `struct btrfs_key`; includes `linux/types.h`.
- Integration role: lets other Btrfs code request formatted dumps without exposing implementation details from `print-tree.c`.
- Risks/study notes: caller must provide a buffer of at least `BTRFS_ROOT_NAME_BUF_LEN` for dynamic root names such as tree reloc entries.
