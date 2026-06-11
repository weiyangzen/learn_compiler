# Research: sources/binutils-gdb/gas/testsuite/gas/microblaze/relax_size.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/relax_size.s`
Single-function MicroBlaze size/relaxation test using `braid label` followed by `.size func, . - func`. It checks that relaxation does not corrupt symbol size accounting; risk is that only one forward-branch layout is covered.
