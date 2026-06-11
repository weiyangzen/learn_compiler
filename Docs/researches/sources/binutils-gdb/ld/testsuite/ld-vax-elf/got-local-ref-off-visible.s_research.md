# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-visible.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-visible.s`
Visible-symbol offset variant of the VAX address test. It materializes `bar_visible`, `bar_visible+1`, `bar_visible+2`, plus `bar_hidden` and `baz`. Integration is to contrast visible and hidden symbol handling under the same relocation shapes. Risk/study: visible symbols may require more conservative linkage semantics.
