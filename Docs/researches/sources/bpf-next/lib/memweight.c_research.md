# Research: sources/bpf-next/lib/memweight.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/memweight.c`
- Purpose: count set bits across an arbitrary memory region.
- Important symbols/configuration: exported `memweight(const void *ptr, size_t bytes)` handles unaligned leading bytes, aligned bulk via `bitmap_weight()`, and trailing bytes.
- Dependencies: `hweight8`, `bitmap_weight`, `BUG_ON`.
- Integration role: byte-buffer bitcount helper, more general than word-aligned bitmap-only helpers.
- Risks/study notes: explicit final-byte loop exists to preserve correctness on big-endian systems; large bulk sizes trip a defensive `BUG_ON`.
