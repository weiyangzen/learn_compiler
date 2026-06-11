# Research: sources/bpf-next/crypto/khazad.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/khazad.c`
- Purpose: registers the `khazad` 64-bit block cipher with fixed 16-byte keys and 8 rounds.
- Important symbols: `struct khazad_ctx` stores expanded encrypt/decrypt round keys; `khazad_setkey()` builds `E[]` using large precomputed T-tables and round constants `c[]`, then derives `D[]`; `khazad_crypt()` performs the round function with table lookups and a masked final round.
- Dependencies/integration: uses basic cipher API registration, unaligned big-endian loads/stores, and large static lookup tables `T0`..`T7`.
- Risks/study notes: this is classic table-driven block-cipher code, so the key schedule and final-round masking are the critical study areas. Like `fcrypt.c`, `key_len` is not locally validated; enforcement relies on crypto API metadata.
