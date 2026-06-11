# Research: sources/bpf-next/arch/sparc/include/asm/vaddrs.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/vaddrs.h`
Purpose: sparc32 virtual-address layout constants for SRMMU, fixmap, IO mappings, debugger, PROM, and DVMA. It defines nocache virtual base/size policy, fixed-address enum under highmem, `FIXADDR_*` helpers, and fixed ranges like `IOBASE_VADDR` and `DVMA_VADDR`. Integration is with MM, kmap, IO remap, and SRMMU nocache allocation; risk is hardcoded address-space partitioning.
