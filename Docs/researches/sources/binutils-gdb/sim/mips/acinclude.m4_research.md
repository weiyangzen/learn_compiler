# Research: sources/binutils-gdb/sim/mips/acinclude.m4

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mips/acinclude.m4`
- Purpose: configure-time logic for selecting MIPS simulator subtarget flags, architectural bitsizes, FPU width, and instruction-engine generation mode (`SINGLE`, `M16`, `MULTI`).
- Important symbols/configuration: sets `SIM_MIPS_SUBTARGET`, `SIM_MIPS_BITSIZE`, `SIM_MIPS_FPU_BITSIZE`, `SIM_MIPS_GEN`, `SIM_MIPS_SINGLE_FLAGS`, `SIM_MIPS_M16_FLAGS`, and, for `MULTI`, generates `mips/multi-run.c` and `mips/multi-include.h` plus lists of generated sources/objects/configs.
- Dependencies/integration: tied to target triple matching and igen-generated engines; emitted variables feed make/configure logic and runtime dispatch among machine variants via BFD machine IDs and ELF flags.
- Risks/study notes: this file is ABI/build critical because it changes code generation and runtime engine selection; MULTI mode shell-generates C source during configure, so debugging build issues requires following the emitted artifacts, not just this macro file.
