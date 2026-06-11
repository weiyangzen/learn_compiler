# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/booke.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/booke.s`
Purpose: positive BookE-specific opcode coverage. Symbols/config: `#as: -mbooke`, cache/TLB, `rfci`, `wrtee`, DCR accesses, `mfsprg`/`mtsprg` aliases. Integration role: checks feature gating and alias handling for BookE cores. Risks/study: comments/organization highlight interrupt/TLB instructions as the target-specific pieces.
