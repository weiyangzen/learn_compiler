# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-sym32.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-sym32.s`
Purpose: tests `dla/lw/sw/usw` over absolute 64-bit constants, symbol references, symbol+addend forms, and the `.set nosym32` / `.set sym32` toggle. Key symbols are `small_comm`, `big_comm`, `small_data`, `big_data`, `extern`, and section choices (`.sdata`, `.data`, `.comm`); risk is symbol-size-sensitive relocation choice and mode-dependent acceptance of 32-bit symbolic address assumptions.
