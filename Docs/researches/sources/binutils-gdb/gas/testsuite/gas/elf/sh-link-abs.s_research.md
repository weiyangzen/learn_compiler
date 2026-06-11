# Research: sources/binutils-gdb/gas/testsuite/gas/elf/sh-link-abs.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/sh-link-abs.s`
Purpose: `sh_link`/link-symbol regression where `__patchable_function_entries` links to `foo`, but `foo` is later `.set` to absolute `0x1000`. Integration role: section-link target resolution when a symbol stops being section-relative.
