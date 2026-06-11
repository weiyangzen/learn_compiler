# Research: sources/bpf-next/fs/ocfs2/symlink.c

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/symlink.c`
- Purpose: fast-symlink support for OCFS2, specifically reading inline symlink contents from the dinode into the page cache/folio cache.
- Main logic: `ocfs2_fast_symlink_read_folio()` reads the inode block, takes `fe->id2.i_symlink` as inline link data, bounds length with `ocfs2_fast_symlink_chars()`, and copies it into the folio including the trailing NUL.
- Exposed ops: `ocfs2_fast_symlink_aops` provides `.read_folio`; `ocfs2_symlink_inode_operations` uses generic `page_get_link` plus OCFS2 getattr/setattr/xattr/fiemap hooks.
- Dependencies: inode-block read path, fast-symlink size helper from other OCFS2 code, folio API, and regular inode attribute/xattr operations.
- Risks: correctness assumes on-disk fast symlink data is NUL-terminated within `ocfs2_fast_symlink_chars()`, because the code copies `len + 1`; corruption in inline symlink contents would surface here.
