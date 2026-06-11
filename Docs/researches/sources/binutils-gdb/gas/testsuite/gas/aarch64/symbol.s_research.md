# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol.s`
Parser test for symbol names in expressions, including `$`-prefixed struct members and symbols colliding with register names (`x2`, `s2`). It depends on GAS expression parsing rather than AArch64 encoding, and it guards against register-tokenization overshadowing ordinary symbols.
