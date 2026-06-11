# Research: sources/binutils-gdb/include/aout/aout64.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/include/aout/aout64.h`
Central a.out object-format definition header: it describes on-disk exec headers, symbol tables, standard/extended relocations, magic numbers, and many `N_*` layout/address macros for text/data/reloc/string offsets. It depends on BFD types/macros and target-specific page/layout macros; its role is ABI-critical for legacy a.out backends, and the main study note is that much behavior is macro-overridable and heuristic, especially around ZMAGIC/QMAGIC layout and endianness/word-size coupling.
