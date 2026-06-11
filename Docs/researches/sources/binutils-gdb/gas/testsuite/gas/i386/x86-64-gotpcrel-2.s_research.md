# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gotpcrel-2.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gotpcrel-2.s`
Purpose: test `@GOTPCREL` relocations used in data-movement and `push` expressions with additive offsets.

Important symbols/configuration: `.text`, label `foo`; `movq foo@GOTPCREL(%rip), %rax`, then `push foo@GOTPCREL + eight(%rip)` and `push foo@GOTPCREL - eight(%rip)`, with `.equ eight, 8`.

Dependencies: depends on ELF x86-64 relocation expression parsing, symbol arithmetic around `@GOTPCREL`, and RIP-relative addressing.

Integration role: narrow relocation-expression regression test, especially for arithmetic around a relocation modifier.

Risks: small and expression-specific. The actual relocation type/emission is not visible without assembler output.

Study notes: this file is mainly about parser acceptance of relocation-plus-constant syntax, not instruction variety.
