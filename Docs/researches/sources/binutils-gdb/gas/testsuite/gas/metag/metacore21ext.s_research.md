# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metacore21ext.s

Source group: `group-000257-040dd53b84f4`
Grouped report: `Docs/researches/groups/group-000257-040dd53b84f4_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metacore21ext.s`

Purpose: assembler acceptance test for Meta core 2.1 extension instruction forms. The file is a minimal `.text` sequence that exercises specific operand/register variants and post-increment addressing modes, likely to verify that GAS accepts and encodes these mnemonics on the intended architecture revision.

Important symbols/configuration: there are no labels or directives beyond `.text`; coverage is entirely instruction-driven. The first line tests `MUL D0Re0,D0Ar6,D0Ar2`. The remaining `MOVL` lines probe special source registers or aliases such as `RABZ`, `RAWZ`, `RADZ`, `RABX`, `RAWX`, `RADX`, `RAMX`, and `RAM16X` combined with memory operands like `[D0.1++]`, `[D1.1++]`, `[A0.2++]`. The repeated use of numbered register-bank/address-unit syntax suggests this file is checking parser and encoder support for newly added register names plus auto-increment forms.

Dependencies: depends on GAS Meta target support for these exact mnemonics, register classes, and bracketed post-increment syntax. It also implicitly depends on the testsuite harness comparing successful assembly and, elsewhere, expected encodings or diagnostics.

Integration role: this is a target-specific conformance probe in `gas/testsuite`, likely used to prevent regressions when changing Meta instruction parsing or opcode tables. It complements negative tests by ensuring extension-only operands remain accepted.

Risks: because the file has no comments, expected failures/successes are encoded only by the fact that the source exists; if ISA rules change, the intent may be unclear. The test is also narrow: it samples syntax forms but does not show expected machine code, relocation behavior, or edge cases around invalid increments/register combinations.

Study notes: the strongest signal is operand coverage, not program behavior. Read this as a parser/encoding matrix fragment: one arithmetic op plus several `MOVL` cases spanning `D` and `A` address bases and multiple extension register names.
