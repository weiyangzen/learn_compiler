# Research: sources/binutils-gdb/elfcpp/elfcpp_swap.h

Source group: `group-000169-90ec7380e1b3`
Grouped report: `Docs/researches/groups/group-000169-90ec7380e1b3_research.md`

## `sources/binutils-gdb/elfcpp/elfcpp_swap.h`
- Purpose: endian-conversion and load/store primitives for ELF scalar fields, with aligned, unaligned, and 32-bit-aligned 64-bit access paths.
- Important symbols: `Endian`, `Valtype_base`, `Convert_endian`, `Convert`, `Swap`, `Swap_unaligned`, and `Swap_aligned32`; fallback `bswap_16/32/64` implementations gated by `config.h`.
- Dependencies: includes generated `config.h` for `WORDS_BIGENDIAN`, `HAVE_BYTESWAP_H`, and `HAVE_DECL_BSWAP_*`; optionally uses `<byteswap.h>` and GCC builtins.
- Integration role: this is the foundational portability layer used by every accessor/writer in `elfcpp`; it keeps higher-level code mostly field-centric instead of byte-centric.
- Risks: `Swap` uses typed-pointer reinterpretation and therefore assumes alignment; callers must choose `Swap_unaligned` when necessary. Behavior also depends on configure-time feature probes being accurate.
- Study notes: the design separates “host vs target endian” (`Convert`) from memory access policy (`Swap*`), which explains why higher layers can stay template-only and branch-free.
