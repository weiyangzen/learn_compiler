# Research: sources/bpf-next/fs/ext2/xattr_trusted.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext2/xattr_trusted.c`
- Purpose and integration: trusted namespace xattr handler for ext2.
- Important symbols/config: `ext2_xattr_trusted_list()` exposes names only to `CAP_SYS_ADMIN`; get/set forward through `EXT2_XATTR_INDEX_TRUSTED`; `ext2_xattr_trusted_handler` binds prefix, list predicate, and operations.
- Risks and study notes: authorization for trusted xattrs is intentionally namespace-specific here, not inside the core xattr engine. Study with `ext2_xattr_prefix()` in `xattr.c` to see how list visibility is filtered.
