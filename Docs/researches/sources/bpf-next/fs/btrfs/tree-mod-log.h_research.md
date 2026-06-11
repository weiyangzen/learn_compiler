# Research: sources/bpf-next/fs/btrfs/tree-mod-log.h

Source group: `group-003548-403150f49bef`
Grouped report: `Docs/researches/groups/group-003548-403150f49bef_research.md`

## `sources/bpf-next/fs/btrfs/tree-mod-log.h`
Purpose: public interface for the tree modification log subsystem.

Important symbols/configuration: `struct btrfs_seq_list` represents a log user pinned at a sequence number; `BTRFS_SEQ_LIST_INIT` and `BTRFS_SEQ_LAST` support initialization and sentinel comparisons. `enum btrfs_mod_log_op` defines the replayable mutation types: key replace/add/remove, removal during free/move, move, and root replace.

Dependencies: forward-declares `extent_buffer`, `btrfs_fs_info`, and `btrfs_root`; consumers need Linux list support.

Integration role: exposes the logging API to mutation sites and the rewind API to readers needing historical tree state.

Risks: API users must correctly pair `btrfs_get_tree_mod_seq()` / `btrfs_put_tree_mod_seq()` and pass the right op kind for replay to remain valid.

Study notes: use this header to map callsites into two categories: write-side logging (`insert_*`, `free_eb`) and read-side reconstruction (`rewind`, `get_old_root`, `old_root_level`, `lowest_seq`).
