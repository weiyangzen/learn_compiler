# Research: sources/bpf-next/tools/dma/dma_map_benchmark.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/dma/dma_map_benchmark.c`
- Purpose: userspace driver for debugfs DMA mapping benchmark ioctl.
- Important symbols: CLI options for threads/seconds/node/bits/direction/delay/granule/mode, `struct map_benchmark`, `DMA_MAP_BENCHMARK`, and printed latency statistics.
- Dependencies/integration: opens `/sys/kernel/debug/dma_map_benchmark`, populates the UAPI struct from `linux/map_benchmark.h`, and invokes a single ioctl.
- Risks/study notes: parameter validation is explicit and reflects kernel-side maxima. This is a thin wrapper, so the real semantics live in the kernel debugfs benchmark implementation.
