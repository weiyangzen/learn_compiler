# Research: sources/bpf-next/fs/ext2/symlink.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext2/symlink.c`
- Purpose and integration: declares the inode operation tables for ext2 symlinks, splitting regular symlink handling from “fast symlink” handling.
- Important symbols/config: `ext2_symlink_inode_operations` uses `page_get_link`; `ext2_fast_symlink_inode_operations` uses `simple_get_link`; both share `ext2_getattr`, `ext2_setattr`, and `ext2_listxattr`.
- Risks and study notes: this file is intentionally thin; the key distinction is storage mode of symlink contents, while attribute and xattr behavior is unified. Study together with inode creation logic elsewhere to see when fast symlinks are selected.
