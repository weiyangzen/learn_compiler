# Research: sources/bpf-next/fs/btrfs/orphan.c

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/orphan.c`
- Purpose: tiny helper implementation for inserting and deleting orphan items in a Btrfs tree.
- Important symbols: `btrfs_insert_orphan_item` and `btrfs_del_orphan_item`.
- Dependencies: transaction handle, root, key types (`BTRFS_ORPHAN_OBJECTID`, `BTRFS_ORPHAN_ITEM_KEY`), path allocation, tree search/insert/delete helpers.
- Integration role: encapsulates the specific tree-key format for orphan tracking so callers do not open-code it.
- Risks: very small surface, but correctness depends on using the exact key tuple and on caller transaction context. Delete returns `-ENOENT` if item not found.
- Study notes: this file is straightforward; the main thing to retain is the orphan key shape and that both helpers allocate their own `btrfs_path`.
