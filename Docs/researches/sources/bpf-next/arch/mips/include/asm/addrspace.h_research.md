# Research: sources/bpf-next/arch/mips/include/asm/addrspace.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/addrspace.h`
Purpose: core MIPS virtual/physical address-space macros for 32-bit and 64-bit kernels. Key symbols: `KSEGX`, `CPHYSADDR`, `XPHYSADDR`, `CKSEG0ADDR/CKSEG1ADDR`, `PHYS_TO_XKPHYS`, segment base constants. Dependencies/integration: heavily reused by board code, MMIO access, firmware trampolines, and barrier code. Risks/study: some macros intentionally truncate to 32-bit physical space while others preserve 64-bit values; callers must pick the right family.
