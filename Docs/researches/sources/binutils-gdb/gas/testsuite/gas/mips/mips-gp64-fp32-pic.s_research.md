# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp64-fp32-pic.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp64-fp32-pic.s`
Purpose: PIC test under 64-bit GPRs but 32-bit FPR mode, adding real 64-bit address/data pseudos like `dla`, `uld`, `usd`, and large compare macros (`bgt`, `bleu`) that expand into multi-instruction sequences. Key symbols are still `shared/unshared/end`; risk is 64-bit GPR macro synthesis combined with 32-bit FP restrictions.
