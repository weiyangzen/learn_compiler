# Research: sources/bpf-next/arch/mips/include/asm/hazards.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/hazards.h`
- Purpose: central hazard-barrier definitions for TLB, CP0, IRQ, instruction, and FPU sequencing across many MIPS core families.
- Important symbols/config: `___ssnop`, `___ehb`, config-specific definitions for `__mtc0_tlbw_hazard`, `instruction_hazard()`, `__enable_fpu_hazard`, plus C and assembler wrappers.
- Dependencies/integration/risk: heavily config-dependent on CPU family and ISA revision. This is correctness-critical infrastructure for exception/TLB/FPU code; wrong selection causes subtle pipeline hazards. Study with actual affected call sites and CPU errata.
