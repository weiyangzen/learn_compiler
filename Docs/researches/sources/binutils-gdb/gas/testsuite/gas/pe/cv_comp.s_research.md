# Research: sources/binutils-gdb/gas/testsuite/gas/pe/cv_comp.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/cv_comp.s`
Purpose: tests CodeView compressed signed/unsigned integer directives. Symbols/config: many `.cv_ucomp`/`.cv_scomp` literals, separator `"!"`, later difference expressions `addrN - addr1`, and staged `.data`/`.text` fragments to force fragment boundaries. Integration role: verifies variable-length integer encoding and expression evaluation in CodeView records. Risks/study: the cross-fragment address deltas are deliberate edge coverage.
