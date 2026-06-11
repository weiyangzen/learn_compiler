# Research: sources/binutils-gdb/gdb/i386-gnu-tdep.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-gnu-tdep.c`
- Purpose: GNU Hurd i386 ABI support, mostly signal-trampoline recognition and gregset/sigcontext register mapping.
- Important symbols: `gnu_sigtramp_code`, `i386_gnu_sigtramp_start`, `i386_gnu_sigtramp_p`, `i386_gnu_sigcontext_addr`, `i386_gnu_sc_reg_offset`, `i386gnu_gregset_reg_offset`, `i386gnu_init_abi`.
- Dependencies: `extract-store-integer.h` for stack decoding, glibc and SVR4 shared-library helpers, generic i386 ELF ABI.
- Integration role: registers `GDB_OSABI_HURD`, enables TLS module address fetch via SVR4 link-map lookup, and teaches GDB how to unwind Hurd signal handlers.
- Risks: trampoline detection falls back to literal code matching in inferior memory, so any libc trampoline rewrite can break unwinding; offsets are sourced from Hurd headers and are fixed-width 32-bit assumptions.
- Study notes: unlike BSD/Linux files using `tramp_frame`, this one uses `tdep->sigtramp_p`/`sigcontext_addr` callbacks and static offset tables.
