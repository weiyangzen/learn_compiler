# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relocs-errors.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relocs-errors.s`
Purpose: negative relocation-suffix compatibility test. Important symbols/config: jump/jl/jeq with `@plt` and `@pcl`. Dependencies: relocation-type restrictions per instruction class. Integration role: ensures assembler rejects nonsensical reloc use on certain control-flow mnemonics. Risks/study: small but ABI-important.
