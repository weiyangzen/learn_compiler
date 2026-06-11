# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-hidden.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-hidden.s`
VAX reference test emphasizing hidden local symbol offset access. Function `foo` takes addresses of `bar_hidden`, `bar_hidden+1`, `bar_hidden+2`, `bar_visible`, and `baz`. Integration checks whether hidden-symbol accesses remain local/optimizable. Study note: this is the hidden-focused counterpart to the visible/external variants.
