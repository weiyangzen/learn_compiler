# Research: sources/bpf-next/fs/nilfs2/dir.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/dir.c`
- Purpose/integration: NILFS directory-entry implementation, adapted from ext2-style linear directory blocks but using folio/pagecache helpers. Provides lookup, readdir, add/remove/set link, empty-dir checks, and initial `.`/`..` creation.
- Key symbols/deps: record-length converters, `nilfs_check_folio()` validator, `nilfs_get_folio()`, `nilfs_find_entry()`, `nilfs_add_link()`, `nilfs_delete_entry()`, `nilfs_make_empty()`, and `nilfs_empty_dir()`. Depends on `nilfs_get_block()`, buffer-backed write helpers, and `struct nilfs_dir_entry` on-disk layout.
- Risks/study notes: page validation is strict and logs structural corruption such as zero-length entries, cross-block spans, bad inode numbers, or misaligned records. Mutation paths lock folios and call `nilfs_prepare_chunk()/nilfs_commit_chunk()`; directory size/block-count mismatches are treated as filesystem errors.
