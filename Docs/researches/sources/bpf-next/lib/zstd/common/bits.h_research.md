# Research: sources/bpf-next/lib/zstd/common/bits.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/bits.h`
- Bit-manipulation helpers used across zstd/FSE/HUF: count-leading/trailing-zero functions, endian-aware common-byte count, high-bit lookup, and rotate-right helpers.
- Important symbols are `ZSTD_countTrailingZeros32/64()`, `ZSTD_countLeadingZeros32/64()`, `ZSTD_NbCommonBytes()`, and `ZSTD_highbit32()`; it depends on `mem.h`.
- Study note: many entropy and match-finding routines lean on these helpers for portable performance; fallback de Bruijn implementations are the non-builtin path to inspect.
