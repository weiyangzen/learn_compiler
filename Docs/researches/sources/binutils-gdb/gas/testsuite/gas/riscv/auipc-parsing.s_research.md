# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/auipc-parsing.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/auipc-parsing.s`
Purpose: negative parser test for `u`-type operands. Symbols/config: rejects register second operand, bare symbol without `%hi()`, and malformed `%hi` without parentheses on `auipc/lui`. Integration role: ensures strict operand-class parsing for upper-immediate instructions. Risks/study: concise grammar-spec file.
