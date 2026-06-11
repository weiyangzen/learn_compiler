# Research: sources/bpf-next/arch/s390/include/asm/dma-types.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/dma-types.h`
Purpose/role: strongly typed 31-bit and 64-bit DMA address wrappers for s390 channel I/O. It defines `dma32_t`, `dma64_t`, and conversion/arithmetic helpers like `virt_to_dma32()`, `dma32_to_virt()`, and `dma64_add()`.

Dependencies/integration: CIO/CCW/FCX/EADM structs use these types to model architected address fields. Study note: the helpers intentionally separate absolute-address DMA from normal virtual pointers, and 31-bit DMA fields remain important on this architecture.
