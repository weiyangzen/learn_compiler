# Research: sources/bpf-next/fs/befs/datastream.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/befs/datastream.c`
- Purpose: map BeFS file logical offsets to disk block runs and read datastream-backed content.
- Key symbols: `befs_read_datastream()`, `befs_fblock2brun()`, `befs_read_lsymlink()`, `befs_count_blocks()`, `befs_find_brun_direct()/indirect()/dblindirect()`, `BAD_IADDR`.
- Dependencies/integration: uses `io.c` block reads, `befs_sb_info` geometry (`block_shift`, AG layout), and endian conversion helpers; powers regular-file reads, long symlinks, and B+tree node reads.
- Risks/study notes: direct and indirect mapping are straightforward; double-indirect math is the most fragile area and should be studied carefully for index arithmetic and bounds handling.
