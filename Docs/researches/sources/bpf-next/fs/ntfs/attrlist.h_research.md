# Research: sources/bpf-next/fs/ntfs/attrlist.h

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/attrlist.h`
- Purpose: exports the attribute-list maintenance API.
- Important symbols/configuration: declarations for `ntfs_attrlist_need()`, `ntfs_attrlist_entry_add()`, `ntfs_attrlist_entry_rm()`, and `ntfs_attrlist_update()`.
- Dependencies: includes `attrib.h`, so consumers get both attribute-list and attribute-search types together.
- Integration role: thin boundary that lets attribute management code update `$ATTRIBUTE_LIST` without duplicating structure knowledge.
- Risks: minimal by itself; the real complexity is hidden behind functions that mutate both in-memory list buffers and on-disk metadata.
- Study notes: use this with `attrlist.c` and the attribute-list branches in `attrib.c`; the exported surface is intentionally small.
