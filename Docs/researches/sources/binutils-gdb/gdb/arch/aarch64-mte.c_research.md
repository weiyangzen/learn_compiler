# Research: sources/binutils-gdb/gdb/arch/aarch64-mte.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-mte.c`
- Purpose: generic AArch64 MTE helpers for granule counting and logical tag insertion/extraction in addresses.
- Important symbols: `aarch64_mte_get_tag_granules`, `aarch64_mte_make_ltag_bits`, `aarch64_mte_make_ltag`, `aarch64_mte_set_ltag`, `aarch64_mte_get_ltag`.
- Dependencies/integration: depends on constants from `aarch64-mte.h`; used by higher-level tagged-address and memory-tag features.
- Risks: arithmetic assumes non-overflowing `addr + len - 1`; correctness depends on caller using valid 64-bit tagged-address conventions.
- Study notes: this file is about logical top-byte tags, not packed storage tags.
