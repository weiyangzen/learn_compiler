# Research: sources/bpf-next/drivers/media/pci/bt8xx/btcx-risc.c

Source group: `group-002155-49d3cd7dca29`
Grouped report: `Docs/researches/groups/group-002155-49d3cd7dca29_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/btcx-risc.c`
- Purpose: small shared allocator for coherent RISC DMA memory used by bt8xx/cx2388x-style engines.
- Important symbols/configuration: `btcx_riscmem_alloc`, `btcx_riscmem_free`, static debug param `btcx_debug`, and static allocation counter `memcnt`.
- Dependencies: PCI DMA API and `btcx-risc.h`.
- Integration role: provides a reusable memory container for drivers that generate hardware-executed RISC instruction streams; this file does allocation only, not instruction encoding.
- Risks: reallocation only frees when the existing buffer is smaller than requested, so oversized buffers persist; `memcnt` is global debug state only and not synchronization-protected.
- Study notes: freeing zeroes the struct with `memset`, so all callers must treat `struct btcx_riscmem` as invalid after `btcx_riscmem_free`.
