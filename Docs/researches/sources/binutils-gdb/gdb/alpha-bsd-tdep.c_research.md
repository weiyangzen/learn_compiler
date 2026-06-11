# Research: sources/binutils-gdb/gdb/alpha-bsd-tdep.c

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/alpha-bsd-tdep.c`
Purpose: Alpha BSD register marshalling helpers shared by BSD-native/core-file code.

Important symbols/configuration:
- `alphabsd_supply_reg` / `alphabsd_fill_reg` map BSD general registers to/from GDB.
- `alphabsd_supply_fpreg` / `alphabsd_fill_fpreg` do the same for floating-point registers.
- Assumes BSD register structure layout where PC and FPCR occupy fixed slots.

Dependencies/integration:
- Thin wrappers over generic Alpha helpers: `alpha_supply_int_regs`, `alpha_fill_int_regs`, `alpha_supply_fp_regs`, `alpha_fill_fp_regs`.
- Used by `alpha-bsd-nat.c` and likely by Alpha BSD core/regset code.

Risks:
- Layout assumptions are encoded in constants like “PC is at slot 32” and “FPCR is at slot 33”; ABI drift would break register mapping silently.

Study notes:
- Small but central ABI adapter.
- Best read alongside the corresponding system `struct reg`/`struct fpreg` definitions if debugging register mismatches.
