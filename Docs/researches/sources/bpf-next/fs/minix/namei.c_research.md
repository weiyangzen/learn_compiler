# Research: sources/bpf-next/fs/minix/namei.c

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/minix/namei.c`
- Purpose: Minix directory inode operations for lookup, create, link/unlink, mkdir/rmdir, rename, symlink, mknod, and tmpfile.
- Important symbols:
  - `minix_lookup()` bounds filename length against `s_namelen`, resolves inode numbers via `minix_inode_by_name()`, and returns aliases through `d_splice_alias()`.
  - `minix_mknod()`, `minix_tmpfile()`, `minix_symlink()`, `minix_link()`, `minix_mkdir()`, `minix_unlink()`, `minix_rmdir()`, `minix_rename()` implement the actual directory mutations.
  - `minix_dir_inode_operations` registers these hooks with VFS.
- Dependencies/integration:
  - Depends on Minix directory helpers declared in `minix.h`: `minix_add_link`, `minix_find_entry`, `minix_make_empty`, `minix_empty_dir`, `minix_set_link`, `minix_dotdot`.
  - Uses generic helpers like `page_symlink()`, `finish_open_simple()`, link-count helpers, and dentry instantiation helpers.
- Risks/edge cases:
  - Several operations accept `struct mnt_idmap *idmap` but ignore it; `minix_create()` even hardcodes `&nop_mnt_idmap` when calling `minix_mknod()`.
  - `minix_unlink()` and `minix_rmdir()` explicitly treat suspicious link counts as corruption via `minix_error_inode(...); return -EFSCORRUPTED`.
  - `minix_mkdir()` returns `ERR_PTR(err)` even on success via the `out:` path with `err == 0`; callers must expect the filesystem-specific `mkdir` hook contract used by VFS.
- Study notes:
  - Rename handles directory-specific `..` patching through `minix_dotdot()` and `minix_set_link()`.
  - Hard-link and tmpfile support are present, but implementation quality should be read alongside generic VFS idmap expectations in `fs/namei.c`.
