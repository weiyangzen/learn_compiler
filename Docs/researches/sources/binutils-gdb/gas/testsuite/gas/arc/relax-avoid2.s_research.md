# Research: sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/relax-avoid2.s`
Purpose: anti-relaxation for PLT call. Important symbols/config: `bl @test@plt`. Dependencies: relaxer must preserve PLT relocation semantics. Integration role: ensures linker-call indirection is not optimized away. Risks/study: tiny but ABI-critical.
