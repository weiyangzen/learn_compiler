# Research: sources/bpf-next/arch/m68k/include/asm/m525xsim.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/m525xsim.h`
Purpose: SIM definitions for ColdFire 5249/5251/5253-family parts, including primary and secondary MBAR regions. Important symbols are `MCF_MBAR2`, the main `MCFSIM_*` blocks, secondary interrupt controller priority/vector registers, peripheral bases, `MCFINTC2_VECBASE`, GPIO interrupt IRQs, and the `m5249c3_setup` assembler macro for board bring-up. Integration role is both register catalog and early-boot board setup support. Risks/study notes: this file is unusually board-aware; the assembly macro hardcodes PLL and chip-select setup, so reuse outside that board family is risky.
