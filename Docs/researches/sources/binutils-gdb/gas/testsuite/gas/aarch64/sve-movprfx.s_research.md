# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx.s`
Purpose: broad positive syntax matrix for `movprfx` itself, covering uppercase/lowercase, full-register and element-sized forms, `/z` and `/m` predicates, multiple predicate registers, and extreme vector register numbers. Important symbols are the exhaustive combinations of `z0/z1/z31` and `p0/p2/p7` across `.b/.h/.s/.d`. Integration role: validates canonical parsing and case-insensitivity of the prefix instruction. Study note: this file establishes the accepted surface syntax before later files test sequencing rules.
