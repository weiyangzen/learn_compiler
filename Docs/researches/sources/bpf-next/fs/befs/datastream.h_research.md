# Research: sources/bpf-next/fs/befs/datastream.h

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/befs/datastream.h`
- Purpose: public datastream API.
- Key symbols: prototypes for `befs_read_datastream`, `befs_fblock2brun`, `befs_read_lsymlink`, `befs_count_blocks`, plus `BAD_IADDR`.
- Dependencies/integration: shared by `btree.c` and `linuxvfs.c`.
- Risks/study notes: interface assumes caller already has host-decoded `befs_data_stream`.
