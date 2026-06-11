# Research: sources/bpf-next/arch/sh/boards/mach-x3proto/ilsel.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boards/mach-x3proto/ilsel.c`
Purpose: SH-X3 proto helper for programming ILSEL interrupt mux registers and tracking allocated interrupt levels. Key symbols: `ilsel_level_map`, `ilsel_offset()`, `mk_ilsel_addr()`, `mk_ilsel_shift()`, `ilsel_enable()`, `ilsel_enable_fixed()`, `ilsel_disable()`. Dependencies/integration: uses raw MMIO, bitmap/bitops helpers, and `ilsel_source_t` from `<mach/ilsel.h>`; board setup code consumes returned bit numbers as IRQ identifiers. Risks/study notes: `ilsel_enable()` has no exhaustion check for all 15 levels, fixed-level API trusts caller’s `level` range, and the software bit index/IRQ numbering intentionally runs reversed to match hardware IRL layout.
