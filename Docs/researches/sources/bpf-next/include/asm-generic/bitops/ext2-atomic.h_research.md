# Research: sources/bpf-next/include/asm-generic/bitops/ext2-atomic.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/ext2-atomic.h`
- Purpose: spinlock-based ext2 atomic bitmap helpers for environments lacking sufficient atomic bitops.
- Important symbols: lock-taking `ext2_set_bit_atomic` and `ext2_clear_bit_atomic`.
- Dependencies/integration: relies on `spin_lock()` and little-endian non-atomic helpers.
- Risks/study notes: much heavier than atomic-instruction versions and only as correct as the caller’s lock discipline.
