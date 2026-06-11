# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/vsx3.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/vsx3.s`
Purpose: VSX3/POWER9-style coverage with prefixed loads/stores, new compares, half-precision conversions, and quad ops. Symbols/config: `lxvx/lxvl/lxvll`, `stxv*`, `xscmpeqdp`, `xxperm`, `xscvhpdp/xscvdphp`, quad-precision families `xsaddqp/...`. Integration role: validates a large later VSX feature set. Risks/study: dense but clustered; group by memory, DP compare/test, HP convert, then quad-precision.
