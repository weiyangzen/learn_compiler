# Research: sources/bpf-next/arch/m68k/math-emu/fp_emu.h

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_emu.h`
Shared emulator header defining high-level C macros for NaN/zero tests, FPSR updates, normalization/conversion glue via inline asm calls, and assembly macros for FPSR bit access. It imports `asm/math-emu.h`, exposes `fp_QNaN`/`fp_Inf`, and provides the `fp_monadic_check`/`fp_dyadic_check` conventions used throughout the C math code. This is the interface layer between C helpers and assembly conversion routines.
