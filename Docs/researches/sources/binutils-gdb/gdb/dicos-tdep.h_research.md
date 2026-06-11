# Research: sources/binutils-gdb/gdb/dicos-tdep.h

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/dicos-tdep.h`
Purpose: public declarations for the DICOS target-dependent helpers. Exposes only `dicos_init_abi` and `dicos_load_module_p`. Dependencies are implicit on `gdbarch` and `bfd`. Integration role: consumed by DICOS architecture/OSABI setup code elsewhere. Risk/study note: thin header; behavior is entirely defined in the `.c` implementation.
