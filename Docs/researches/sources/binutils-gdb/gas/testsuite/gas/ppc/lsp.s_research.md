# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/lsp.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/lsp.s`
Purpose: very large positive coverage for PA LSP instruction set. Symbols/config: hundreds of `z*` vector/DSP/load-store/multiply/dot-product forms with alias `.equ` operands. Integration role: comprehensive parser/encoding smoke test for the extension. Risks/study: best approached as a syntax inventory; the operand naming conventions (`UIMM_2`, `crD`, `offset`) are useful guides.
