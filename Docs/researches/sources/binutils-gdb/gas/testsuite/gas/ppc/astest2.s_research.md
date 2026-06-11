# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/astest2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/astest2.s`
Purpose: variant expression/branch test with reordered sections and conditional-branch suffix forms. Symbols/config: `four=4`, labels `a/b/.L1/.L2`, many branches and `.long` expressions, `ble-/bgt+/...`. Integration role: covers same arithmetic issues plus more branch-condition syntax and section-crossing symbol definitions. Risks/study: useful for local label and condition-suffix parsing.
