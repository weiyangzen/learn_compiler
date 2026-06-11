# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-cfcmov.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-cfcmov.s`
Covers APX conditional moves with `cfcmov*` plus promoted `cmov*` three-operand forms, then expands all condition codes with `.irp`; both syntaxes are included; role is validating EVEX-promoted/NDD conditional-move semantics and aliases; risk is source/dest order confusion and overlap with legacy CMOV rules.
