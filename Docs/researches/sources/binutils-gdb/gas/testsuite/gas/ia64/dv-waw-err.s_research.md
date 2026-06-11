# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/dv-waw-err.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/dv-waw-err.s`
Very broad negative WAW hazard suite for IA-64, structurally parallel to `dv-raw-err.s` but aimed at double writes to the same modeled resource. It exercises AR/CR/PSR/predicate/register-resource cases, includes comments about non-violating exceptions, and depends heavily on `.explicit`, stops, and serializing instructions. Risk is similar to `dv-raw-err.s`: excellent breadth, but difficult maintenance and debugging.
