# Research: sources/bpf-next/fs/xfs/scrub/parent.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/parent.c`
- Purpose: scrubs parent relationships, either by validating `..` against a parent directory on legacy filesystems or by cross-checking parent-pointer xattrs against forward dirents on parent-pointer filesystems.
- Important symbols: `xchk_parent`, `xchk_parent_validate`, `xchk_parent_pptr`, `xchk_parent_scan_attr`, `xchk_parent_finish_slow_pptrs`, `xchk_parent_count_pptrs`, `xchk_pptr_looks_zapped`.
- Dependencies/integration: uses `xchk_dir_walk`, `xchk_dir_lookup`, `xchk_xattr_walk`, `xfs_parent_from_attr`, `xfarray`/`xfblob` staging for deferred revalidation, and explicit lock-cycling helpers when parent directories cannot be locked immediately.
- Risks/study notes: parent-pointer validation is concurrency-sensitive; deferred parent pointers may need revalidation after dropping ILOCK. `xchk_pptr_looks_zapped` is important because inode/ifork repair can temporarily zero attr-fork state, and parent-pointer scrub must treat that as “postpone” instead of “corrupt”.
