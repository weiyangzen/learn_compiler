# Research: sources/bpf-next/arch/mips/include/asm/io.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/io.h`
- Purpose: core MIPS MMIO/PIO, ioremap, DMA-cache, and string-I/O implementation header.
- Important symbols/config: port-base handling, `virt_to_phys`, `ioremap/_cache/_wc`, huge macro generators for `read[bwlq]/write[bwlq]` and port I/O, DMA cache maintenance hooks, `csr_in32/out32`, and generic-io integration.
- Dependencies/integration/risk: depends on swizzle/address-mangling from `mangle-port.h`, cache/CCA definitions, CPU feature queries, and optional noncoherent DMA hooks. This is a critical ABI/ordering layer: barriers, byte swapping, 64-bit access emulation, and cache maintenance all vary by config and CPU.
