# Research: sources/binutils-gdb/gas/testsuite/gas/elf/attach-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/attach-1.s`
Purpose: positive ELF group-attachment test showing `.attach_to_group foo.group` can attach an already-defined `.text` section to a previously defined group section. The group is created via `.section foo, "G", %progbits , foo.group`. Integration role: section-group metadata directives.
