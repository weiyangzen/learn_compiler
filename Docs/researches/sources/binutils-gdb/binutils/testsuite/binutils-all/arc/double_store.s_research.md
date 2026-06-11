# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/arc/double_store.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/arc/double_store.s`
Purpose: ARC assembly testcase for the `std r0r1, [r3]` double-store mnemonic. It uses normal assembly syntax.

Important symbols/configuration: `.cpu HS`, entry label `__start`, one `std` instruction. This tests assembler acceptance and emitted encoding for paired-register stores.

Integration role: complements decode-only tests by covering front-end parsing for ARC double-register operands. The named start symbol may also simplify disassembly baselines.

Risks/study notes: very focused; failures likely indicate operand parser or opcode table regressions.
