# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/variant_cc-1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/variant_cc-1.s`
Purpose: exercises RISC-V `.variant_cc` metadata across global/default, hidden, local, and IFUNC symbols, with matching and non-matching symbol families (`cc_*` vs `nocc_*`). Important symbols: `.variant_cc` directives, `.type ... %gnu_indirect_function`, visibility controls, and a call to each symbol from the shared code body. Integration role: tests how variant calling-convention marking propagates to relocations and symbol table state. Risk/study note: many labels are just aliases on one linear code stream; the linker metadata, not control flow, is the real subject.
