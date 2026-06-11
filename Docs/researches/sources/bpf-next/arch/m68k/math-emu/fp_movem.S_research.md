# Research: sources/bpf-next/arch/m68k/math-emu/fp_movem.S

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_movem.S`
Implements `fmovem` for FP data registers and FP control registers. It parses static or dynamic register masks, decodes memory addressing, moves 96-bit FP regs or 32-bit control regs in either direction, and updates emulated `FPCR/FPSR/FPIAR` plus cached rounding/precision fields. Study note: the file has two distinct flows (`fp_fmovem_fp` and `fp_fmovem_cr`) sharing decode macros but using different register-width/layout logic.
