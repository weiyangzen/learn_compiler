# Research: sources/bpf-next/include/linux/jhash.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/jhash.h`
- Purpose: exposes Linux’s adapted Bob Jenkins 32-bit hash routines for byte streams and `u32` arrays.
- Important symbols: `jhash()`, `jhash2()`, `jhash_1word/2words/3words()`, `__jhash_mix`, `__jhash_final`, `JHASH_INITVAL`, `jhash_size()`, `jhash_mask()`.
- Dependencies: `rol32()` from `<linux/bitops.h>` and unaligned access helpers from `<linux/unaligned.h>`.
- Integration role: generic hash primitive for hash tables and lookup structures where a fast non-cryptographic hash is sufficient.
- Risks: result is explicitly endianness-dependent for `jhash()`, so hashes are not portable across architectures or suitable for persistent/interchange formats.
- Study notes: `jhash2()` assumes aligned `u32` input semantics; `jhash()` is the arbitrary-byte fallback.
