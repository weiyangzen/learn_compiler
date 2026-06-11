# Research: sources/binutils-gdb/gas/testsuite/gas/i386/unary.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/unary.s`
Uses unary operators `+`, `-`, `!`, and `~` inside displacement expressions, including bracketed forms like `[!1](%eax)`; role is expression-parser precedence and unary folding in memory operands; risk is unusual logical-not and bitwise-not handling in address expressions.
