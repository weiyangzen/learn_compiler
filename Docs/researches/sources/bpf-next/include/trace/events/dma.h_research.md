# Research: sources/bpf-next/include/trace/events/dma.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/dma.h`
- Purpose: comprehensive tracing for DMA mapping/unmapping, allocation/free, scatter-gather mapping, sync-for-CPU/device operations, and error paths.
- Important symbols/configuration: DMA direction enum values are exported with `TRACE_DEFINE_ENUM`; `decode_dma_data_direction()` and `decode_dma_attrs()` turn direction/attribute bitmasks into strings. Reusable event classes cover map/unmap/alloc/free/sync patterns.
- Dependencies: `linux/tracepoint.h`, `linux/dma-direction.h`, `linux/dma-mapping.h`, `trace/events/mmflags.h`.
- Integration role: gives a generic DMA observability layer across device drivers, centered on device name, DMA/physical addresses, sizes, directions, GFP flags, and DMA attrs.
- Risks: scatter-gather traces can be large; `dma_map_sg` explicitly truncates to `DMA_TRACE_MAX_ENTRIES` and marks the trace as `[TRUNCATED]`. `dma_map_sg_err` prints physical addresses under a `dma_addrs` label, which readers should notice.
- Study notes: this header is a strong example of tracepoints as cross-subsystem infrastructure, not tied to one driver family.
