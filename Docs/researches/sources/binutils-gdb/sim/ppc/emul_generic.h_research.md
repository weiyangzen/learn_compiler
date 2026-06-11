# Research: sources/binutils-gdb/sim/ppc/emul_generic.h

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/emul_generic.h`
Declares the generic emulation ABI: synthetic instruction constants, opaque `os_emul_data`, handler function typedefs, `struct _os_emul`, the syscall descriptor framework, and memory/tree helper prototypes. Integration role is the common contract between PSIM core and per-environment emulators like BUGAPI and CHRP. Study notes: this header is the best starting point for understanding how emulation hooks are registered and which helper services are considered reusable.
