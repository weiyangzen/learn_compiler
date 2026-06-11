# Research: sources/binutils-gdb/gdb/m68k-tdep.h

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m68k-tdep.h`
- Purpose: shared declarations for m68k target-dependent code.
- Important symbols: `enum m68k_regnum`, `M68K_NUM_REGS`, `M68K_MAX_REGISTER_SIZE`, `enum struct_return`, `enum m68k_flavour`, `struct m68k_gdbarch_tdep`, `m68k_svr4_init_abi`, `m68kbsd_fpreg_offset`.
- Configuration: `m68k_gdbarch_tdep` stores jump-buffer metadata, struct/pointer return registers, float-return mode, flavour, FP presence, and cached register types.
- Dependencies: `gdbarch.h`.
- Integration role: contract shared by generic core, BSD/Linux OSABI files, and native register-access code.
- Risks: many behaviors are indirect through `m68k_gdbarch_tdep`; inconsistencies between stored ABI knobs and caller expectations would be hard to debug.
- Study notes: reading this first helps decode how `m68k-tdep.c` parameterizes per-ABI behavior.
