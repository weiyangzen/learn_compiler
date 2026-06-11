# Research: sources/bpf-next/fs/isofs/export.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/export.c`
Purpose: NFS export support for ISOFS using custom file handle encoding tied to on-disk directory record location. Important symbols: `isofs_export_iget()`, `isofs_export_get_parent()`, `isofs_export_encode_fh()`, `struct isofs_fid`, `isofs_fh_to_dentry()`, `isofs_fh_to_parent()`, `isofs_export_ops`. Dependencies/integration: relies on normalized directory identifiers (`i_iget5_block`/`offset`) from `isofs.h` and `isofs_iget()`. Risks/study notes: handle format is constrained by NFSv2 length, so offsets are packed into 16-bit fields; parent lookup assumes normalized directory state and that `..` is the second entry.
