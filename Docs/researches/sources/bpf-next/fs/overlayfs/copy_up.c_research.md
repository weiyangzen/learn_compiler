# Research: sources/bpf-next/fs/overlayfs/copy_up.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/overlayfs/copy_up.c`
- Purpose: implements overlayfs copy-up of data and metadata from lower to upper layers, including temp-file/workdir strategies, origin/index bookkeeping, xattr/ACL/fileattr preservation, metacopy, and fs-verity-related state.
- Important symbols: `ovl_copy_xattr()`, `ovl_copy_up_file()`, `ovl_copy_fileattr()`, `ovl_encode_real_fh()`, `ovl_copy_up_ctx`, `ovl_copy_up_workdir()`, `ovl_copy_up_tmpfile()`, `ovl_need_meta_copy_up()`, `ovl_copy_up_meta_inode_data()`, public entry points `ovl_maybe_copy_up()`, `ovl_copy_up()`, `ovl_copy_up_with_data()`.
- Dependencies/integration: deeply tied to overlayfs inode/dentry/index/xattr helpers, security hooks, exportfs FH encoding, workdir/indexdir handling, and write-credential overrides.
- Risks/study notes: copy-up correctness depends on ordering: data before metadata/xattrs to avoid capability loss, then origin/metacopy/index updates; sparse-file handling optimizes via `SEEK_DATA`; this file is central to redirect/index/metacopy semantics; `ovl_set_origin_fh()` visibly dereferences `fh->buf` even though callers may pass `fh == NULL`, which looks like a concrete null-deref hazard.
