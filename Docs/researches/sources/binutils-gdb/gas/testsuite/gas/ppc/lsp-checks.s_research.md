# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/lsp-checks.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/lsp-checks.s`
Purpose: negative operand-validation suite for PA LSP instructions. Symbols/config: many `.equ` invalid values for odd GPRs, bad UIMMs, illegal offsets; then many deliberately invalid `z*` instructions. Integration role: ensures assembler enforces operand alignment, parity, zero/nonzero, and immediate-step rules. Risks/study: comments effectively document encoding constraints for the LSP extension.
