# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-32l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-32l.c`
Generated common 32-bit Linux ISA 2.05 description; it emits core, ISA-2.05 FPU, and Linux features into `tdesc_powerpc_isa205_32l`. Important detail is `fpscr` being declared as 64 bits here, unlike older 32-bit PowerPC descriptions that use 32-bit `fpscr`; Linux adds `orig_r3` and `trap` at 71-72. Integration role is newer user-space ABI coverage; risk is missing the FPU width change when comparing against older targets.
