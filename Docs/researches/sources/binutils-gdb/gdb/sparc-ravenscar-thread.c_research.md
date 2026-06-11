# Research: sources/binutils-gdb/gdb/sparc-ravenscar-thread.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-ravenscar-thread.c`
Registers SPARC-specific Ravenscar thread support. The static `sparc_register_offsets` table maps architectural register numbers onto Ada runtime thread-descriptor / saved-stack layouts, and `register_sparc_ravenscar_ops` installs a `ravenscar_arch_ops` object into `gdbarch`. Study note: this file is mostly ABI data; suspicious offsets like `0x99`/`0xBB` for some FP registers are worth cross-checking against the referenced GNAT layout when auditing.
