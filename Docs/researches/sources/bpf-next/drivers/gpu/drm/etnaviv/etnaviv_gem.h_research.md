# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem.h

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem.h`
- Purpose: etnaviv GEM private type definitions and submission object layout.
- Important symbols/configuration: `struct etnaviv_gem_object`, `struct etnaviv_vram_mapping`, `struct etnaviv_gem_ops`, `struct etnaviv_gem_submit`, `struct etnaviv_gem_submit_bo`, `is_active()`, `MAX_CMDS`.
- Dependencies: DRM GEM base types, DMA reservation, command buffers, driver-private context/MMU types.
- Integration role: shared type contract between GEM allocation, MMU mapping, scheduler submission, and dump/debug paths.
- Risks: `struct etnaviv_gem_submit` ends with a flexible array `bos[]`; callers must size allocations correctly. `gpu_active` is only an atomic flag/count, so detailed execution ownership is elsewhere.
- Study notes: `etnaviv_gem_submit` is the per-ioctl bundle tying together scheduler job, cmdbuf, BO mappings, PM requests, and fence state.
