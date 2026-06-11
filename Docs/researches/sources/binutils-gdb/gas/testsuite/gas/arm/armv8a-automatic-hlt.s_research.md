# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8a-automatic-hlt.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8a-automatic-hlt.s`
Purpose: automatic feature selection test for `hlt`, `stlexd`, `sevl` in Thumb. Important symbols/config: no explicit `.arch`. Dependencies: GAS auto-enabling of required ARMv8 features from mnemonic use. Integration role: verifies instruction-driven architecture promotion. Risks/study: the mixture of mnemonics may drive multiple feature bits.
