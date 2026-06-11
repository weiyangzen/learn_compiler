# Research: sources/bpf-next/arch/alpha/include/asm/word-at-a-time.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/word-at-a-time.h`
Purpose: Alpha implementation of generic zero-byte scanning primitives. Key symbols: `has_zero()`, `prep_zero_mask()`, `find_zero()`, `zero_bytemask()`. Depends on `__kernel_cmpbge` and optionally `__kernel_cttz`. Role: supports fast string/memchr-style generic routines. Risks/study: non-EV67 fallback does a manual bit search; zero-mask format is Alpha-specific.
