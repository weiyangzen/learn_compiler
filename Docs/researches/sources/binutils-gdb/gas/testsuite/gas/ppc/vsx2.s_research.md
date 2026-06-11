# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/vsx2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/vsx2.s`
Purpose: VSX2/POWER8 scalar-SP and move/conversion coverage. Symbols/config: `lxsiwzx/lxsiwax`, `mfvsr*`, `mtvsr*`, `lxsspx/stxsspx`, scalar SP arithmetic, logical `xxlorc/xxlnand/xxleqv`, DP<->SP conversions. Integration role: checks later VSX subset enablement and alias mapping (`mffprd`, `mfvrd`, etc.). Risks/study: compare with `power8.s` for same instruction families in a smaller context.
