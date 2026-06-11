# Research: sources/binutils-gdb/gdb/ft32-tdep.h

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/ft32-tdep.h`
- Purpose: FT32 target-private `gdbarch` extension type.
- Important symbols/configuration: `ft32_gdbarch_tdep` only stores `pc_type`, a pointer-to-function type used when reporting the PC register.
- Dependencies: includes `gdbarch.h` and relies on GDB’s `gdbarch_tdep_base`.
- Integration role: consumed by `ft32-tdep.c` during `gdbarch` construction and register typing.
- Risks: minimal surface area; main sensitivity is that `pc_type` must stay consistent with FT32 address-space semantics.
- Study notes: this header is intentionally tiny; most FT32 behavior lives entirely in the `.c` file.
