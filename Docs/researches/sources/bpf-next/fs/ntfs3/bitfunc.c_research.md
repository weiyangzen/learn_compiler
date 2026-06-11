# Research: sources/bpf-next/fs/ntfs3/bitfunc.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs3/bitfunc.c`
- Purpose: low-level helpers to test whether arbitrary bit ranges are all clear or all set.
- Important symbols/config:
  - `are_bits_clear()`
  - `are_bits_set()`
  - Uses `fill_mask[]`, `zero_mask[]`, and `BITS_IN_SIZE_T`.
- Dependencies/integration:
  - Used by bitmap-management code for free/used-range checks.
  - Optimizes by aligning to `size_t` boundaries when possible.
- Risks:
  - Correctness depends on careful handling of partial bytes/words and on callers supplying valid bit ranges.
- Study notes:
  - Small but performance-sensitive utility; good to understand before reading `bitmap.c`.
