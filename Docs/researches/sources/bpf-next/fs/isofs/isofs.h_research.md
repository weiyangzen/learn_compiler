# Research: sources/bpf-next/fs/isofs/isofs.h

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/isofs.h`
Purpose: shared ISOFS internal ABI for inode/superblock private state, on-disk number decoding, inode lookup helpers, and exported function declarations. Important symbols: `enum isofs_file_format`, `struct iso_inode_info`, `struct isofs_sb_info`, `isonum_711/723/733`, `iso_date()`, `isofs_get_ino()`, `isofs_normalize_block_and_offset()`, `isofs_iget*()`. Dependencies/integration: used across all ISOFS sources to unify metadata decoding and inode normalization semantics, especially for NFS/export and directory handling. Risks/study notes: endian helpers intentionally ignore some big-endian duplicates because mastering tools are known broken; normalization to the `.` entry is fundamental for consistent directory identity.
