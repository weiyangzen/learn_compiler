# Research: sources/bpf-next/fs/ntfs3/attrlist.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs3/attrlist.c`
- Purpose: manage NTFS attribute lists (`ATTR_LIST`) for inodes whose attributes span multiple MFT records.
- Important symbols/config:
  - Lifecycle: `ntfs_load_attr_list()`, `al_destroy()`, `al_update()`.
  - Traversal/search: `al_enumerate()`, `al_find_le()`, `al_find_ex()`, `al_find_le_to_insert()`.
  - Mutation: `al_add_le()`, `al_remove_le()`.
- Dependencies/integration:
  - Depends on `attr_set_size_ex()` for resizing the on-disk list attribute and on runlist I/O for nonresident lists.
  - Search ordering relies on NTFS sort order by type, name, then VCN.
- Risks:
  - Heavily assumption-driven: list entry sizes, name offsets, sorted ordering, and VCN progression must all remain valid.
  - Corruption handling is defensive but coarse; invalid structures often lead to hard failure.
- Study notes:
  - This is the metadata counterpart to `attrib.c`; read them together.
  - `al_add_le()` shows the full flow: grow in-memory list, resize attribute, then persist.
