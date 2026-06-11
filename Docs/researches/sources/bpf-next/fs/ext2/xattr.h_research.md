# Research: sources/bpf-next/fs/ext2/xattr.h

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext2/xattr.h`
- Purpose and integration: public ext2 xattr on-disk format and API contract header.
- Important symbols/config: defines `struct ext2_xattr_header`, `struct ext2_xattr_entry`, namespace indexes, padding/rounding macros (`EXT2_XATTR_LEN`, `EXT2_XATTR_NEXT`, `EXT2_XATTR_SIZE`), cache API declarations, and handler exports. Under `#ifdef CONFIG_EXT2_FS_XATTR`, it exposes the real interfaces; otherwise it provides `-EOPNOTSUPP` stubs and `NULL` handler/list hooks.
- Risks and study notes: this header is the layout authority for xattr block parsing, so alignment macros are important for any ABI-sensitive reasoning. It also documents namespace numbers used by the handler files.
