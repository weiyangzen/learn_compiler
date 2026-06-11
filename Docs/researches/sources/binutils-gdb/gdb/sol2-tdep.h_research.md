# Research: sources/binutils-gdb/gdb/sol2-tdep.h

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/sol2-tdep.h`
- Purpose: declarations for Solaris ABI hooks implemented in `sol2-tdep.c`.
- Exposes `sol2_sigtramp_p` and `sol2_init_abi`.
- Depends on `frame_info_ptr` and `gdbarch_info` types from broader GDB headers.
- Integration role: lets Solaris OSABI initializers connect signal-trampoline recognition and architecture setup.
- Study note: this header confirms the file’s public surface is intentionally narrow and architecture-focused.
