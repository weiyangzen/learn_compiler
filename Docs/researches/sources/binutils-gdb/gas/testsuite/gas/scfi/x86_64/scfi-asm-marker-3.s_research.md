# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-asm-marker-3.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-asm-marker-3.s`
Purpose: SCFI testcase for interleaved `.text` and `.rodata` within a function body. Symbols/config: `main`; section switch to emit constants, then resumes code and normal epilogue. Dependencies/integration: SCFI must ignore non-code sections and continue the same function correctly. Risks/study: realistic and important for mixed-section assembly.
