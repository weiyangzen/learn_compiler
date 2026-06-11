# Research: sources/binutils-gdb/sim/riscv/local.mk

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/local.mk`
- Purpose: build rules for the RISC-V simulator.
- Important symbols/config: `AM_CPPFLAGS_%C% = -DWITH_TARGET_WORD_BITSIZE=$(SIM_RISCV_BITSIZE)`; library includes `interp.o`, `machs.o`, `sim-main.o`, `sim-resume.o`; standalone `run` links `nrun.o` plus `libsim.a`.
- Dependencies/integration: depends on configure substitution from `acinclude.m4` and shared sim object lists.
- Risks/study notes: compile-time word size controls significant code shape, including which `SIM_MACH` objects exist.
