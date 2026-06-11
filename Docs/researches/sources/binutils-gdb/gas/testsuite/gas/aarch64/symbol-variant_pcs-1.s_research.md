# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol-variant_pcs-1.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol-variant_pcs-1.s`
Test for `.variant_pcs` on symbol `foobar`, with branch references and a data relocation via `.xword foobar`. It integrates with ELF symbol-attribute emission and relocation handling, ensuring the variant PCS flag survives use in code and data.
