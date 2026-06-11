# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_benchmark.c

Source group: `group-001787-84cabc946fc7`
Grouped report: `Docs/researches/groups/group-001787-84cabc946fc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_benchmark.c`
- Purpose: simple in-driver BO move benchmark for copy engines, measuring VRAM/GTT transfer throughput via DMA and blit paths.
- Important symbols/config: copy-method constants, `RADEON_BENCHMARK_ITERATIONS`, common mode-size table, and core helpers `radeon_benchmark_do_move()`, `radeon_benchmark_move()`, `radeon_benchmark()`.
- Dependencies/integration: uses Radeon BO create/reserve/pin/unpin APIs, `radeon_copy_dma()`, `radeon_copy_blit()`, fence wait/unref, and logs throughput with `DRM_INFO`.
- Risks/study notes: benchmark is synchronous and fence-waits after every copy, so it measures end-to-end serialized throughput rather than queue depth/latency hiding. Error cleanup is manual but straightforward; the biggest behavioral dependency is whether the ASIC advertises DMA/blit copy hooks.
