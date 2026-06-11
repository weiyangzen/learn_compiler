# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/drivers/ioat/hw.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/drivers/ioat/hw.h`
Purpose: descriptor and device-ID definitions for Intel IOAT DMA engines. Important symbols: many PCI device IDs, version constants, and descriptor layouts for DMA copy, XOR, PQ, update, and raw forms. Integration role: hardware description layer for the VFIO IOAT backend. Risks/study notes: most structures are only partially used by the visible driver (`ioat.c` mainly uses `ioat_dma_descriptor`), but stale definitions would still be dangerous if future tests expand coverage.
