# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/userdef.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/userdef.cc`
Purpose: exhaustive user-defined operator fixture. `A1` implements nearly every arithmetic, logical, relational, shift, assignment, unary, and increment/decrement operator, plus streaming friend `operator<<`; `A2`, `Member`, and `Container` add unary plus, call operators, pointer-to-member, and dereference operator coverage. Integration role is evaluating/operator resolution in GDB; risk is intentionally noisy runtime output, but symbol richness is the point.
