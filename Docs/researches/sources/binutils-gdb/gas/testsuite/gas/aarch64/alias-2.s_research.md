# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/alias-2.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/alias-2.s`
Tests ARMv8.2 AArch64 alias/disassembly preference for `bfm`/`bfi`/`bfc` and byte-reverse aliases using compact macros over register and immediate combinations. Key symbols are `bfm_inst`, `bfc_inst`, and `rev_inst`; it integrates with assembler plus disassembler alias preference logic, and the risk is subtle because source correctness depends on dump-side expectations not shown here.
