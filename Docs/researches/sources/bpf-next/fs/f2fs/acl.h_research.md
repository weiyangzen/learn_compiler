# Research: sources/bpf-next/fs/f2fs/acl.h

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/f2fs/acl.h`
- Purpose: on-disk ACL format definitions and ACL API exposure for F2FS.
- Important symbols: `F2FS_ACL_VERSION`, `struct f2fs_acl_header`, `f2fs_acl_entry`, `f2fs_acl_entry_short`; public hooks `f2fs_get_acl`, `f2fs_set_acl`, `f2fs_init_acl`.
- Configuration role: `CONFIG_F2FS_FS_POSIX_ACL` gates the real declarations; otherwise the header stubs ACL support out and makes `f2fs_init_acl()` a no-op.
- Integration role: this header is the ABI contract between `acl.c` and the rest of F2FS/VFS ACL code.
- Risks: packed layout compatibility matters; changes here affect on-disk ACL encoding.
- Study notes: pair this with `acl.c` to understand why some entries use the short form and others carry `e_id`.
