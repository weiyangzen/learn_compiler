# Research: sources/bpf-next/fs/quota/quota_tree.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/quota_tree.c`
- **Purpose:** Shared trie-based on-disk quota tree implementation for v2 quota formats: block allocation, leaf entry lookup, insert/delete, scanning next ID, and quota record IO.
- **Important symbols/config:** Internal geometry helpers `__get_index`, `get_index`, `qtree_dqstr_in_blk`; exported helpers `qtree_entry_unused`, `qtree_write_dquot`, `qtree_delete_dquot`, `qtree_read_dquot`, `qtree_release_dquot`, `qtree_get_next_id`. `MAX_QTREE_DEPTH` limits recursion.
- **Dependencies:** Uses `struct qtree_mem_dqinfo` and format callbacks `dqi_ops` from the v2 layer, plus filesystem `quota_read/quota_write`, `mark_info_dirty`, `from_kqid`, and quota error logging.
- **Integration role:** `quota_v2.c` provides format-specific serialization/deserialization and delegates generic tree storage mechanics here.
- **Risks:** Corruption handling is prominent: range checks, cycle detection, and block-header validation return `-EUCLEAN`/`-EIO`. Many operations allocate temporary buffers and recurse, so memory pressure and deep-tree assumptions matter. Free-list and tree-link consistency are delicate.
- **Study notes:** Follow the storage model first: root at `QT_TREEOFF`, internal blocks of child references, leaf data blocks with `qt_disk_dqdbheader` plus packed records. Then inspect `find_free_dqentry`, `do_insert_tree`, and `remove_tree` as the core mutators.
