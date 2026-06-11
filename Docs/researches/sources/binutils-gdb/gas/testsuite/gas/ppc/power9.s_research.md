# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/power9.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/power9.s`
Purpose: very broad POWER9-era coverage. Symbols/config: count-trailing-zero, BCD, quad-precision scalar ops, vector insert/extract, prefixed-like loads/stores, PC-relative/system/TLB features, half-precision conversions, `addpcis/subpcis`, copy/paste, `darn`, `msgsync`, more VSX compare/exp/test ops. Integration role: validates large late-generation opcode surface and many newly added aliases. Risks/study: one of the densest PPC fixtures; treat as a feature map, not linear executable code.
