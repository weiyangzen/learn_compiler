# Research: sources/bpf-next/fs/ext2/xattr_user.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext2/xattr_user.c`
- Purpose and integration: user namespace xattr handler for ext2.
- Important symbols/config: listing and get/set are gated by mount option `XATTR_USER` via `test_opt(...)`; operations forward through `EXT2_XATTR_INDEX_USER`; `ext2_xattr_user_handler` exposes the `user.` prefix.
- Risks and study notes: behavior is mount-option dependent, not purely feature-bit dependent. When debugging “missing xattrs”, distinguish unsupported namespace from absent on-disk xattr blocks.
