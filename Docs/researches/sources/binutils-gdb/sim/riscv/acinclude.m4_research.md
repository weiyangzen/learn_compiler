# Research: sources/binutils-gdb/sim/riscv/acinclude.m4

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/acinclude.m4`
- Purpose: configure-time selection of RISC-V simulator word size.
- Important symbols/config: computes `SIM_RISCV_BITSIZE`, default `64`, overridden to `32` for `riscv32*` targets, then `AC_SUBST`s it.
- Dependencies/integration: consumed by `sim/riscv/local.mk` as `-DWITH_TARGET_WORD_BITSIZE=$(SIM_RISCV_BITSIZE)`.
- Risks/study notes: only visible choices are 32/64 in target matching, though later code contains RV128 scaffolding behind preprocessor guards.
