# Research: sources/binutils-gdb/sim/testsuite/h8300/subx.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/subx.s`
- Purpose: extensive `subx` regression across byte/word/long widths, immediate/register/memory source-destination combinations, and carry-in behavior.
- Important symbols/configuration: fixtures `byte_src/dest`, `word_src/dest`, `long_src/dest`; paired tests `_0`/`_1` distinguish carry clear vs set. H8SX-only blocks cover memory addressing modes and wider forms.
- Dependencies/integration: relies on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc) for carry setup and flag checks; strong integration test for both ALU-with-carry semantics and complex memory operand encodings.
- Risks: some comments say “sum” where subtraction is meant, indicating copy/paste drift. A few operand names/comments (`rs8` on word/long cases) are stale.
- Study notes: this file is a better semantic reference for subtract-with-borrow than `subb.s`, especially because it explicitly checks carry-in effects.
