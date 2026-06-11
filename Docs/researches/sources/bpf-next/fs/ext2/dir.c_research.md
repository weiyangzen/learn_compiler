# Research: sources/bpf-next/fs/ext2/dir.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/dir.c`
- Implements ext2 directory data layout handling on top of folios/pagecache: validation, lookup, iteration, insertion, deletion, empty-dir checks, and `.`/`..` initialization.
- Important symbols: `ext2_readdir()`, `ext2_find_entry()`, `ext2_add_link()`, `ext2_delete_entry()`, `ext2_make_empty()`, `ext2_empty_dir()`, `ext2_set_link()`, `ext2_dir_operations`. Record-length conversion helpers handle the 64 KiB-block special case.
- Dependencies/integration: uses `ext2_get_block()` for write preparation, inode iversion for readdir cookies/revalidation, file type feature bits from the superblock, and is called by namespace ops in `namei.c`.
- Risks/study notes: directory integrity checks are strict and produce filesystem errors on malformed entries; folio kmap nesting rules matter here; directory edits must preserve chunk alignment and rec_len invariants or later scans will fail.
