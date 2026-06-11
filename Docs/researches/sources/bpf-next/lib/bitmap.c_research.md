# Research: sources/bpf-next/lib/bitmap.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bitmap.c`
- Purpose: core out-of-line bitmap operations used when inline helpers are insufficient or need exported definitions.
- Important symbols: boolean/set ops (`__bitmap_equal`, `__bitmap_and`, `__bitmap_or`, `__bitmap_andnot`, etc.), shifts, weight helpers, region search, remap/fold/onto transforms, alloc/free helpers, array conversion helpers for 32/64-bit word-size mismatches.
- Dependencies/config: tied to `linux/bitmap.h` contracts, `BITS_PER_LONG`, optional `CONFIG_NUMA`, and device-managed allocation APIs.
- Integration role: foundational utility layer for cpumasks, nodemasks, and arbitrary kernel bitsets.
- Risks: several routines assume non-inplace use (`bitmap_remap`, `bitmap_onto`, `bitmap_fold`); callers must preserve `nbits` discipline because tail bits are masked only in specific paths.
- Study notes: focus on tail-bit masking behavior and on the ordinal-mapping helpers (`bitmap_pos_to_ord`, `find_nth_bit`) used to build remapping semantics.
