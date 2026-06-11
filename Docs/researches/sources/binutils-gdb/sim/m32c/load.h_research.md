# Research: sources/binutils-gdb/sim/m32c/load.h

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/load.h`
Header for the M32C loader layer. It exports `default_machine`, `m32c_set_mach`, and `m32c_load`, allowing both standalone and GDB modes to share program-loading behavior. Integration role is simple but central because machine selection and PC initialization originate here.
