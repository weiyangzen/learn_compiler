# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-ndd-optimize.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-ndd-optimize.s`
APX NDD corpus deliberately shaped so the assembler can optimize back to shorter legacy encodings when destination choices permit; role is encoding-optimization regression coverage, not just acceptance; risk is optimizer changing semantics while stripping EVEX/NDD state.
