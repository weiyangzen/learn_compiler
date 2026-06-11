# Research: sources/bpf-next/fs/ext2/xattr_security.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext2/xattr_security.c`
- Purpose and integration: security namespace handler for ext2 xattrs and inode security-label initialization hook.
- Important symbols/config: `ext2_xattr_security_get/set()` forward to generic ext2 xattr operations with `EXT2_XATTR_INDEX_SECURITY`; `ext2_init_security()` delegates to LSM via `security_inode_init_security()` and uses `ext2_initxattrs()` callback to materialize returned labels.
- Risks and study notes: behavior is compiled only when `CONFIG_EXT2_FS_SECURITY` is enabled by the header wiring. The initialization path is important because label creation is not just ad hoc xattr setting; it participates in inode creation policy.
