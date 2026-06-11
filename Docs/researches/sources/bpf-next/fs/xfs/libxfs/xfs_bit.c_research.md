# Research: sources/bpf-next/fs/xfs/libxfs/xfs_bit.c

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_bit.c`
- Purpose: generic bitmap helpers used by non-realtime XFS code.
- Important symbols:
  - `xfs_bitmap_empty`: returns 1 if every word is zero.
  - `xfs_contig_bits`: counts contiguous set bits starting at `start_bit`.
  - `xfs_next_bit`: finds the next set bit from `start_bit`, or `-1`.
- Dependencies:
  - Uses bit/word macros from `xfs_bit.h` and kernel bit primitives like `ffz`/`ffs`.
- Integration role: utility layer, not xattr-specific. Included in this work item likely because attr/metadata code depends on broader XFS bit utilities.
- Risks:
  - APIs measure bitmap size in words, not bytes or bits; misuse would silently mis-scan.
  - Logic relies on internal word-size macros such as `BIT_TO_WORD_SHIFT` and `NBWORD` being consistent with map element type.
- Study notes:
  - `xfs_contig_bits` and `xfs_next_bit` both mask off the prefix of the starting word first, then scan whole words; that pattern explains the offset arithmetic.
