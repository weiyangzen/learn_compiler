# Research: sources/bpf-next/include/uapi/linux/map_benchmark.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/map_benchmark.h`
- Purpose: ioctl ABI for a DMA mapping/unmapping benchmark facility.
- Important symbols: `DMA_MAP_BENCHMARK`, max bounds (`DMA_MAP_MAX_THREADS`, `DMA_MAP_MAX_SECONDS`, `DMA_MAP_MAX_TRANS_DELAY`), DMA direction constants, benchmark mode enum, `struct map_benchmark`.
- Dependencies/configuration: depends on timing constants like `NSEC_PER_MSEC` being visible from included kernel headers in broader builds; the struct has reserved expansion space for ABI growth.
- Integration role: userspace submits benchmark parameters and receives aggregate latency stats for DMA map/unmap behavior.
- Risks: parameter bounds matter; callers must keep future-reserved `expansion` bytes sane, and mode-specific interpretation of `granule` is easy to misuse.
- Study notes: `struct map_benchmark` is both request and response; distinguish input knobs from output statistics.
