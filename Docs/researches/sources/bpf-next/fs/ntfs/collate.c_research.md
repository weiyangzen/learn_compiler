# Research: sources/bpf-next/fs/ntfs/collate.c

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/collate.c`
- Purpose: implements NTFS collation rules used for ordered comparisons in indexes and attribute lookup logic.
- Important symbols/configuration: rule-specific comparators for binary blobs, single `le32`, arrays of `le32`, and file names; dispatcher `ntfs_collate()` switches on on-disk collation rule values like `COLLATION_BINARY`, `COLLATION_FILE_NAME`, `COLLATION_NTOFS_ULONG`, and `COLLATION_NTOFS_ULONGS`.
- Dependencies: volume upcase table and filename comparison helpers (`ntfs_file_compare_values()`), plus `cmp_int()` and endian helpers.
- Integration role: used wherever NTFS requires on-disk ordering semantics rather than plain C comparisons, especially for names and indexed records.
- Risks: length validation is uneven by rule; some failures log and return `-EINVAL`, others return `-1/0/1` ordering values, so callers must know the contract. Name collation is explicitly two-stage: ignore-case first, then case-sensitive tie-break.
- Study notes: this file is small but format-critical. Its behavior must match Windows/NTFS ordering expectations for metadata structures to remain searchable.
