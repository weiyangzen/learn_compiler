# Research: sources/bpf-next/fs/minix/dir.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/minix/dir.c`
- Purpose: Minix directory operations over folios/pages, including readdir, lookup, add/delete/set link, empty-dir checks, and creating `.` / `..`.
- Important symbols/config: exported ops are `minix_dir_operations` with `iterate_shared = minix_readdir`. Core helpers are `minix_find_entry()`, `minix_add_link()`, `minix_delete_entry()`, `minix_make_empty()`, `minix_empty_dir()`, `minix_set_link()`, `minix_dotdot()`, and `minix_inode_by_name()`. Layout depends on `sbi->s_dirsize`, `sbi->s_namelen`, and `sbi->s_version` choosing `minix_dirent` vs `minix3_dirent`.
- Dependencies/integration: relies on page-cache/folio helpers, Minix-specific chunk preparation (`minix_prepare_chunk`), and metadata syncing (`minix_handle_dirsync`). It integrates with inode update helpers by marking directory timestamps and dirty state after mutation.
- Risks: directory mutation walks and writes beyond current `i_size` during expansion and depends on page locking for correctness; handling differs subtly between v1/v2 and v3 entry layouts; many helpers return mapped folio memory that callers must release with `folio_release_kmap()`.
- Study notes: `minix_readdir()` and `minix_find_entry()` are the clearest examples of directory layout parsing. `namecompare()` enforces exact-match semantics within fixed-length directory entries.
