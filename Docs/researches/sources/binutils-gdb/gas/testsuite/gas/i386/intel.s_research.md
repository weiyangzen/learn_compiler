# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel.s`
Purpose: massive Intel-syntax baseline file covering the full classic x86 mnemonic surface, alternate operand orders, immediates, addressing expressions, string ops, FPU/MMX/SSE instructions, arithmetic expressions, labels, and special syntax cases. Important symbols/config: labels `foo`, `gs_foo`, `short_foo`, `bar`, `rot5`, `barn`, `.allow_index_reg`; integration role: canonical parser/encoder regression source for Intel syntax on i386; risks/study notes: the breadth is high, so the key study strategy is to sample categories: memory syntax, control transfer, string ops, FPU forms, and expression parsing.
