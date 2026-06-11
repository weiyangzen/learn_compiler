# Research: sources/binutils-gdb/gas/testsuite/gas/i386/addr32.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/addr32.s`
Complement of `addr16.s`: runs in `.code16` and forces 32-bit addressing with `addr32`, including large displacements, immediates, and stack references. Integration role is prefix generation and operand-size/address-size interaction; risk is encoder confusion around 16-bit mode plus 32-bit addresses.
