# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_benchmark.c

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_benchmark.c`
- Purpose: in-kernel BO move benchmark harness, likely triggered via debug/driver controls to measure DMA/VRAM/GTT copy throughput.
- Important symbols/config: `AMDGPU_BENCHMARK_ITERATIONS` is 1024; `AMDGPU_BENCHMARK_COMMON_MODES_N` enumerates 17 display-sized test payloads. `amdgpu_benchmark_log_results` reports Mb/s and MB/s via `dev_info`.
- Core flows: `amdgpu_benchmark_move` allocates source/destination kernel BOs in chosen domains and, if buffer functions exist, calls `amdgpu_benchmark_do_move`, which serially issues `amdgpu_copy_buffer` and waits each fence. `amdgpu_benchmark` selects canned tests: simple 1 MiB transfers, power-of-two sweeps, or common-mode sweeps across GTT/VRAM combinations.
- Dependencies/integration: uses kernel BO allocation helpers, `adev->mman.default_entity` scheduling context, GPU copy engine support via `adev->mman.buffer_funcs`, and fence synchronization.
- Risks: benchmark is synchronous and serial, so it measures latency-inclusive throughput rather than peak pipelined bandwidth. `time_ms` is used as divisor; extremely fast runs would be problematic if it ever reached zero, though 1024 iterations make that unlikely. Only buffer-copy path is benchmarked; CPUs or SDMA/graphics differences are abstracted behind `amdgpu_copy_buffer`.
- Study notes: tests are protected by `adev->benchmark_mutex`, preventing overlapping benchmark runs on the device.
