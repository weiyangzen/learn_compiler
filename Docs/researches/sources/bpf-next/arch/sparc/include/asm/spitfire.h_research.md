# Research: sources/bpf-next/arch/sparc/include/asm/spitfire.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/spitfire.h`
Purpose: sparc64 MMU/cache/TLB register definitions and inline accessors for Spitfire, Cheetah, and sun4v-adjacent CPUs. It defines TLB/MMU register addresses, CPU/chip IDs, `enum ultra_tlb_layout`, cache-line helpers, direct TLB entry read/write functions, and flush primitives for several TLB organizations. Integration is with low-level MMU, cache, fault, and patching code; risk is very high because the file encodes raw ASI accesses and multiple hardware layout assumptions, including known Cheetah double-read quirks.
