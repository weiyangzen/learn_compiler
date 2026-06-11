# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gpu.h

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gpu.h`
Purpose: shared etnaviv GPU state/ABI header. It defines hardware identity data, GPU runtime state, event slots, security modes, MMIO access helpers, and the public function surface used by submit/MMU/scheduler/perfmon code.
Important symbols/config: `struct etnaviv_chip_identity`, `enum etnaviv_sec_mode`, `struct etnaviv_event`, `enum etnaviv_gpu_state`, and `struct etnaviv_gpu`; constants `ETNA_NR_EVENTS`; helpers `gpu_write`, `gpu_read`, `gpu_write_power`, `gpu_read_power`, including the FE double-read workaround and GC300 power-register offset fix. Dependencies are etnaviv cmdbuf/GEM/MMU/driver headers and generated register headers.
Integration role: the common contract tying together platform probe, submit scheduling, MMU restore, PM, fence/event management, and perfmon. Risks/study notes: state fields like `mmu_context`, `completed_fence`, `event_bitmap`, and `freq_scale` are concurrency-sensitive; callers must respect locking implied by helper comments, especially around fence sequencing and MMIO reads.
