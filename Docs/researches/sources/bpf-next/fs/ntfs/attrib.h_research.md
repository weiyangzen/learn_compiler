# Research: sources/bpf-next/fs/ntfs/attrib.h

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/attrib.h`
- Purpose: public interface for NTFS attribute handling and the attribute search context definition.
- Important symbols/configuration: `struct ntfs_attr_search_ctx` tracks current MFT record, attribute pointer, enumeration state, current attribute-list entry, and optional base-record context. `HOLES_NO`/`HOLES_OK` control expansion behavior. `ntfs_attr_size()` abstracts resident vs non-resident payload size. `ntfs_attrs_walk()` is a convenience enumerator built on `ntfs_attr_lookup(AT_UNUSED, ...)`.
- Dependencies: includes `ntfs.h` and `dir.h`, and exposes types such as `struct mft_record`, `struct attr_record`, `struct runlist_element`, and `struct ntfs_inode`.
- Integration role: central API surface for the rest of the NTFS driver; nearly every attribute or extent manipulation path should pass through these declarations.
- Risks: the search context is pointer-rich and mutable; callers must understand when `ctx->mrec`/`ctx->attr` can change after helper calls. Several functions require external lock discipline that is only documented here, not enforced by types.
- Study notes: read this header before `attrib.c`; it explains the contract for context reuse and the split between lookup, mapping, resizing, and removal helpers.
