# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-dma.h

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-dma.h`
- Purpose: public declarations for the IPU6 DMA/MMU mapping helpers.
- Important symbols: `struct ipu6_dma_mapping` holds MMU info plus IOVA domain; API covers cache sync, contiguous alloc/free, mmap, and SG/SG-table map/unmap.
- Dependencies: IOVA, scatterlist, and `ipu6_bus_device`.
- Integration role: small interface layer consumed by buttress, CPD, and FW-comms code.
- Risks: callers must understand that returned DMA handles are IPU6 IOVAs and must use matching unmap/sync helpers.
- Study notes: this header is intentionally thin; the semantics live in `ipu6-dma.c`.
