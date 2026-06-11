# Research: sources/bpf-next/fs/hfs/string.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/string.c`
- Purpose: HFS filename hashing and comparison using Macintosh lexical order.
- Important symbols: `caseorder[256]` is the core ordering/folding table; `hfs_hash_dentry()` computes case-insensitive dcache hashes; `hfs_strcmp()` provides ordering consistent with HFS catalog semantics; `hfs_compare_dentry()` checks equality for dcache lookups.
- Dependencies/integration: used by catalog key comparison, dentry ops in `sysdep.c`, and KUnit tests. `EXPORT_SYMBOL_IF_KUNIT` exposes the functions for unit testing without broad runtime export.
- Risks/study notes: semantics are table-driven, not locale-driven. Equality and ordering intentionally cap names at `HFS_NAMELEN`, so any study of lookup bugs should start with this truncation/folding behavior.
