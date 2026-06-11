# Research: sources/bpf-next/fs/befs/super.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/befs/super.c`
- Purpose: decode and validate the BeFS superblock.
- Key symbols: `befs_load_sb()`, `befs_check_sb()`.
- Dependencies/integration: called from `befs_fill_super()` after raw block read; establishes byte order before any later field decoding.
- Risks/study notes: validation rejects dirty/journaled volumes and oversized block sizes; `ag_shift` mismatch is logged but not fatal, so that path is worth understanding during corruption analysis.
