# Research: sources/binutils-gdb/opcodes/cgen-bitset.c

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/cgen-bitset.c`
- Purpose: tiny utility layer for `CGEN_BITSET`, used to track ISA sets and related capability masks in CGEN infrastructure.
- Important symbols: creation/init (`cgen_bitset_create`, `cgen_bitset_init`), mutation (`cgen_bitset_clear`, `cgen_bitset_add`, `cgen_bitset_set`), queries (`cgen_bitset_contains`, `cgen_bitset_compare`, `cgen_bitset_intersect_p`), copy/union (`cgen_bitset_copy`, `cgen_bitset_union`).
- Data model: bits are stored big-endian within each byte (`1 << (7 - bit_ix)`), and allocated length is `(bit_count / 8) + 1`, giving one spare byte for non-multiple-of-8 sizes.
- Dependencies: only `libiberty` allocation, `cgen/bitset.h`, and `string.h`.
- Integration role: used by CGEN CPU descriptor selection and ISA matching, especially in generated disassembler frontends.
- Risks: no bounds checks on `bit_num` against allocated length; `cgen_bitset_contains(NULL, ...)` returns true as “no restrictions,” which is convenient but easy to misuse semantically.
- Study notes: semantics are intentionally minimal and allocation-owning; callers are responsible for lifecycle and for treating `NULL` masks as wildcard sets.
