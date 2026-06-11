# Research: sources/bpf-next/arch/mips/include/asm/mach-ralink/rt305x/cpu-feature-overrides.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/rt305x/cpu-feature-overrides.h`
Purpose: hard-wires CPU capability macros for RT305x kernels so generic MIPS code compiles for the expected core. Important configuration is the fixed feature matrix (`cpu_has_tlb`, `cpu_has_mips32r2`, `cpu_has_dsp`, no FPU/64-bit) plus 32-byte I/D cache line helpers; it has no local dependencies beyond the generic feature override inclusion model. Integration is compile-time specialization of low-level MM, exception, cache, and atomic code; risk is that any mismatch with real silicon or later variants becomes a silent build-time assumption.
