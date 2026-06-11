# Research: sources/bpf-next/fs/coda/dir.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/dir.c`
Purpose: Coda directory inode/file operations, permission checks, dentry revalidation, inode revalidation, and Venus-directory iteration fallback.
Key symbols: lookup/create/mkdir/link/symlink/unlink/rmdir/rename handlers, `coda_permission`, `coda_venus_readdir`, `coda_readdir`, dentry ops (`coda_dentry_revalidate`, `coda_dentry_delete`), and `coda_revalidate_inode`.
Dependencies/integration: relies heavily on Venus RPCs, permission cache from `cache.c`, inode flagging helpers, and synthetic `.CONTROL` handling.
Risks/study notes: invalidation is cooperative and flag-based (`C_PURGE`, `C_FLUSH`, `C_VATTR`); dentry revalidation may pretend valid if still referenced, deferring purge. Directory iteration can proxy either a normal container `iterate_dir` or Venus dirent format parsing, with explicit sanity checks on record lengths.
