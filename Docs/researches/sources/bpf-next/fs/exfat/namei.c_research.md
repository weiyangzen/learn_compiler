# Research: sources/bpf-next/fs/exfat/namei.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/namei.c`
- Purpose: namespace operations for exFAT: dentry hashing/comparison, lookup, create, mkdir, unlink, rmdir, rename, and empty-slot search.
- Important symbols: `exfat_dentry_ops` and `exfat_utf8_dentry_ops` provide case-insensitive hashing/compare with optional UTF-8 path; `exfat_find_empty_entry()` extends directories when no free dentry range exists; `exfat_add_entry()` builds new FILE/STREAM/NAME records; `exfat_find()` resolves a pathname component into `exfat_dir_entry`; `exfat_rename()` handles same-dir rename, cross-dir move, and overwrite deletion.
- Dependencies: name conversion/upcasing from `nls.c`, record-layer helpers from `dir.c`, cluster allocation from `fatent.c`, inode creation from `inode.c`.
- Integration role: this is the VFS-facing metadata mutation layer sitting atop the raw directory-entry engine.
- Risks/study notes: negative dentry revalidation uses parent i_version snapshots. Trailing-dot policy depends on `keep_last_dots`. Rename/move rewrites multi-entry records and may relocate them if the new name needs more entries than the old record had.
