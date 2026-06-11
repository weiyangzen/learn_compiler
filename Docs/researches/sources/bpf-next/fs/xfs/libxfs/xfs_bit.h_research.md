# Research: sources/bpf-next/fs/xfs/libxfs/xfs_bit.h

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_bit.h`
- Purpose: public bit-manipulation helpers and prototypes for XFS bitmap utilities.
- Important symbols/configuration:
  - Mask helpers: `xfs_mask64hi`, `xfs_mask32lo`, `xfs_mask64lo`.
  - Bit-position helpers: `xfs_highbit32/64`, `xfs_lowbit32/64`.
  - Prototypes for `xfs_bitmap_empty`, `xfs_contig_bits`, `xfs_next_bit`.
- Dependencies:
  - Uses kernel `fls`, `fls64`, `ffs` primitives and integer types.
- Integration role: shared utility header for code that needs compact bit scanning/masking without open-coding kernel primitives.
- Risks:
  - Shift helpers assume caller passes sensible `n`; there is no guard here for undefined shift counts.
  - `xfs_lowbit64` manually splits the 64-bit value into halves, so callers should expect `-1` when no bits are set.
- Study notes:
  - This header is straightforward; the main thing to remember is the return convention: bit index or `-1` if none set.
