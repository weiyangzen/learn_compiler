# Research: sources/bpf-next/kernel/dma/map_benchmark.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/map_benchmark.c`
- Purpose: debugfs/ioctl microbenchmark driver for measuring DMA map/unmap latency on a bound device.
- Important symbols/configuration: `struct map_benchmark_data` stores parameters and aggregate stats; two mode backends implement single-buffer and scatter-gather tests; `do_map_benchmark()` spawns per-run kthreads, aggregates mean and standard deviation, and temporarily changes the device DMA mask; results are exchanged through the `DMA_MAP_BENCHMARK` ioctl defined in `uapi/linux/map_benchmark.h`.
- Dependencies/integration: uses debugfs, kthreads, PCI and platform driver registration, generic DMA API calls (`dma_map_single`, `dma_map_sg`, matching unmaps), and per-device lifetime management via `get_device()` / `put_device()`.
- Risks/study notes: benchmark results are synthetic and sensitive to scheduling/load; only one device/file instance is intended by the debugfs creation pattern; the code carefully restores the original DMA mask after a run, which is important because many drivers expect firmware/arch-provided masks.
