# Research: sources/bpf-next/fs/ntfs/layout.h

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/layout.h`
- Purpose: master on-disk ABI description for NTFS: boot sector, MFT records, attributes, indexes, security structures, reparse points, quotas, flags, and magic constants.
- Important symbols/configuration: packed structures such as `struct ntfs_boot_sector`, `struct mft_record`, `struct attr_record`, `struct index_root`, `struct index_block`, `struct security_descriptor_relative`, `struct reparse_point`, `struct ea_attr`; system enums like `FILE_*`, `AT_*`, `COLLATION_*`, `MFT_RECORD_*`, `FILE_ATTR_*`, `VOLUME_*`; helper macros for file references (`MK_MREF`, `MREF_LE`, `MSEQNO_LE`) and record magic checks (`ntfs_is_*_record`).
- Dependencies: kernel endian/types/bitops/list support; this file is the schema layer other NTFS code depends on.
- Integration role: every parser, validator, allocator, index walker, security handler, and journal/logfile component uses these definitions to interpret disk bytes safely and consistently.
- Risks: ABI-sensitive and packed, so alignment/endian mistakes are fatal. Many enums are encoded as little-endian constants, which is convenient but easy to misuse in host-endian comparisons. Several structures are variable-length and require strict bounds checking by callers.
- Study notes: separate mental models for resident vs non-resident `attr_record`, base vs extent `mft_record`, and root vs allocation index layouts. The `static_assert`s show which fixed sizes are relied on explicitly.
