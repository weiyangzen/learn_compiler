# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/coprmem.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/coprmem.s`
Coprocessor memory-access coverage for indexed and short-memory loads/stores (`cldwx/clddx/cstwx/cstdx/cldws/...`) with `s/m/sm/mb/ma` completers and explicit `%sr0` addressing. It integrates as EA/parser coverage for coprocessor memory forms; the inline comment about gas misparsing `%r5(0,%r4)` records a known syntax ambiguity risk and study target.
