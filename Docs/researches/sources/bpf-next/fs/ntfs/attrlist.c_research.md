# Research: sources/bpf-next/fs/ntfs/attrlist.c

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/attrlist.c`
- Purpose: manages the `$ATTRIBUTE_LIST` stream that indexes attributes/extents spanning multiple MFT records.
- Important symbols/configuration: `ntfs_attrlist_need()` checks whether any list entry points outside the base record; `ntfs_attrlist_update()` resizes and rewrites the on-disk attribute-list attribute from `base_ni->attr_list`; `ntfs_attrlist_entry_add()` inserts a sorted entry for a new attribute/extent; `ntfs_attrlist_entry_rm()` removes one entry and rewrites the list.
- Dependencies: depends on attribute open/lookup/truncate/write helpers from `attrib.c`, MFT mapping, and `struct attr_list_entry` layout rules from included NTFS headers.
- Integration role: supports attribute relocation and extent creation performed by `attrib.c`; without this file, multi-record attributes cannot remain discoverable.
- Risks: entire attribute list is rebuilt in memory for insert/remove, so corruption or allocation failures during rewrite can strand state; ordering is driven by `ntfs_attr_lookup()` semantics, so lookup correctness directly affects list ordering; update path special-cases `FILE_MFT` with retry logic, showing tight coupling to filesystem-critical metadata.
- Study notes: focus on how `base_ni->attr_list` is treated as the canonical in-memory image and `ntfs_attrlist_update()` as the persistence step. This file is small but sits on critical metadata integrity boundaries.
