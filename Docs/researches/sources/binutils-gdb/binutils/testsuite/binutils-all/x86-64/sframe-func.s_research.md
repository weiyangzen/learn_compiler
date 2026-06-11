# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/x86-64/sframe-func.s

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/x86-64/sframe-func.s`
Purpose: handcrafted CFI/unwind fixture. Key details: `.cfi_startproc`/`.cfi_endproc` wrap raw `.long 8` words and CFI directives changing CFA offset, CFA register, and full CFA (`.cfi_def_cfa 7, 8`), plus one saved register offset. Role/risk/study: this is likely for SFrame or unwind translation tests; the interesting part is the interleaving of raw data and CFI state changes.
