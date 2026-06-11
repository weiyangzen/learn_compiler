# Research: sources/bpf-next/fs/autofs/symlink.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/autofs/symlink.c`
- Purpose: minimal symlink inode operations for autofs.
- Key symbols: `autofs_get_link()`, `autofs_symlink_inode_operations`.
- Dependencies/integration: uses `autofs_sbi()`/`autofs_dentry_ino()` to refresh `last_used` for non-daemon accesses; link payload is stored in `inode->i_private` and returned directly.
- Risks/study notes: `!dentry` returns `-ECHILD`, matching RCU/pathwalk expectations; no delayed cleanup is registered because the symlink target buffer lifetime is inode-owned and freed in inode eviction.
