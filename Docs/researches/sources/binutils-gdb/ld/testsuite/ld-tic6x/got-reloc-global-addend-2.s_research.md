# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global-addend-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global-addend-2.s`
Alternative C6x GOT-addend test using `$DPR_GOT(a)+4` with `mvkl`. Purpose is to exercise the immediate-form GOT relocation path rather than memory-operand load form. Integration complements the previous file. Risk/study: `$GOT` and `$DPR_GOT` are related but distinct relocation families.
