# Research: sources/bpf-next/fs/befs/endian.h

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/befs/endian.h`
- Purpose: host/disk endian conversion helpers for all primitive and composite BeFS types.
- Key symbols: `fs64_to_cpu`, `cpu_to_fs64`, `fs32_to_cpu`, `fs16_to_cpu`, `fsrun_to_cpu`, `cpu_to_fsrun`, `fsds_to_cpu`.
- Dependencies/integration: keyed off `BEFS_SB(sb)->byte_order`; included transitively by `befs.h`.
- Risks/study notes: this file is the linchpin for mixed-endian image support; incorrect `byte_order` setup in superblock loading would poison all later decoding.
