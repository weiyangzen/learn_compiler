# Research: sources/bpf-next/lib/crypto/gf128mul.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/gf128mul.c`
- Purpose: older GF(2^128) multiplication helpers, including `x^8` multiply and a 64 KiB precomputed-table multiplier.
- Important symbols/config: reduction tables `gf128mul_table_be`, macros `xda_be`/`xda_le`, `gf128mul_x8_ble()`, `gf128mul_lle()`, `gf128mul_init_64k_bbe()`, `gf128mul_64k_bbe()`, `gf128mul_free_64k()`.
- Dependencies/integration: uses `be128`/`le128` types and helpers from `<crypto/gf128mul.h>`, dynamic allocation via `kzalloc_obj()` and `kfree_sensitive()`.
- Risks/study notes: `gf128mul_lle()` includes explicit cacheline-alignment work to reduce timing leakage from conditional XOR selection, but the 64 KiB table approach is still memory-heavy and not the same design as newer `gf128hash.c`.
