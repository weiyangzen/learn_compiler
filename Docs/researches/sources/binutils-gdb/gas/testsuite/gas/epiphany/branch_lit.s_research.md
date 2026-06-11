# Research: sources/binutils-gdb/gas/testsuite/gas/epiphany/branch_lit.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/branch_lit.s`
Purpose: minimal branch-literal boundary test. Symbols/config: single `beq 256`. Dependencies/integration: checks whether the backend accepts and encodes a raw branch displacement at/near a range boundary. Risks/study: no labels or section setup, so this is purely operand-range coverage.
