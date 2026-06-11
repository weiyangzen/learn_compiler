# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/simd_perm.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/simd_perm.s`
Purpose: SIMD permutation/extract/insert instruction coverage. Symbols/config: many `vext*`, `vins*`, `vsldbi/vsrdbi`, `xxspltiw`, `xxsplti32dx`, `lxvkq`, `xxblendv*`, `xxpermx`. Integration role: validates recent permutation syntax, immediate fields, and 128-bit constant-splat forms. Risks/study: group by byte/half/word/dword lane size to read it.
