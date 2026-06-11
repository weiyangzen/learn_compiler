# Research: sources/elfutils/tests/asm-tst5.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/asm-tst5.c`
- Purpose: like `asm-tst4`, but with 66,000 global symbols, stressing symbol-table scaling alongside large section counts.
- Important symbols: per-section `asm_newsym` plus `asm_adduint32`; final validation again delegated to `elflint`.
- Dependencies: `libasm`, `elflint`, `system.h`.
- Integration role: tests combined pressure on section numbering, symbol tables, and name tables.
- Risks: same external-tool dependence as `asm-tst4`; failures will be coarse-grained unless reproduced with deeper inspection.
- Study notes: useful when touching libasm symbol-index handling or section/symbol table growth logic.
