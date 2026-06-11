# Research: sources/binutils-gdb/gdb/riscv-ravenscar-thread.c

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/riscv-ravenscar-thread.c`
- Purpose: supplies RISC-V register-save layout metadata for Ravenscar task/thread debugging.
- Important symbols/configuration: `LAST_REGISTER` limits the tracked register space to `RISCV_FIRST_FP_REGNUM + 14`; `riscv_ravenscar_ops` fills `reg_offsets[]` with save-area offsets for callee-saved integer registers (`RA`, `SP`, `S0`-`S11`, plus `PC` sharing offset 0) and FP saved registers `FS0`-`FS11`; unsaved/unavailable registers get `-1`. Offsets are scaled by `riscv_isa_xlen(arch)`.
- Dependencies: depends on `ravenscar_arch_ops` infrastructure plus RISC-V register numbering helpers.
- Integration role: `register_riscv_ravenscar_ops` installs an architecture-specific register-offset table into `gdbarch`, allowing Ravenscar support code to recover task contexts from saved register blocks.
- Risks/study notes: the mapping is selective, not complete; callers must tolerate `-1` for unsupported registers. `PC` and `RA` sharing offset 0 is a notable convention that should match the Ravenscar runtime’s context layout exactly.
