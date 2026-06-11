# Research: sources/binutils-gdb/gas/testsuite/gas/macros/test2.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/test2.s`
Recursive macro-expansion test using `.ifc` string comparison to detect exhaustion of argument pairs, emitting `.long` for each argument in sequence. It stresses recursive self-invocation with comma-separated shifting arguments. Study note: the empty-string check is the key construct.
