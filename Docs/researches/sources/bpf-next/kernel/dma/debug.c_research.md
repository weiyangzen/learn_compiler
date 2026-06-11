# Research: sources/bpf-next/kernel/dma/debug.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/debug.c`
- Purpose: DMA-API debugging engine that tracks active mappings, validates lifecycle correctness, and exposes diagnostics through warnings and debugfs.
- Important symbols/configuration: `struct dma_debug_entry` records mapping metadata and optional stack trace; hash buckets index active mappings by DMA address; radix-tree cacheline tracking detects overlapping mappings; debugfs exports `disabled`, `error_count`, filter controls, and `dump`; boot params `dma_debug=`, `dma_debug_entries=`, and `dma_debug_driver=` alter behavior.
- Dependencies/integration: hooks into device/bus core notifiers, debugfs, stacktrace, scatterlist helpers, SWIOTLB, and low-level DMA map/unmap call sites via functions declared in `debug.h`.
- Risks/study notes: some counters/controls are deliberately racy; the subsystem can globally disable itself on allocation failure or cacheline tracker ENOMEM; overlap detection is best-effort and explicitly compensates for repeated identical mappings without IOMMU isolation.
