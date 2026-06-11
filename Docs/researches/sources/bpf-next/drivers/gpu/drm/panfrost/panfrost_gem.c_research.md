# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem.c`
- Purpose: Panfrost GEM/BO implementation on top of DRM shmem, including mappings into Panfrost MMU space, PRIME import/export, cache sync, BO labeling, THP setup, and debugfs accounting.
- Important symbols/config: `panfrost_gem_create()` interprets `PANFROST_BO_NOEXEC`, `PANFROST_BO_HEAP`, `PANFROST_BO_WB_MMAP`; `panfrost_gem_open/close()` allocate per-file MMU mappings with executable-boundary constraints; `panfrost_gem_sync()` performs explicit CPU-cache maintenance on non-WC, non-imported buffers; PRIME paths use custom dma-buf ops.
- Dependencies/integration/risks/study: tightly coupled with MMU, shrinker, debugfs, and ioctl layer; heap BOs are special, 2 MB rounded, lazily fault-mapped, and disallow WB mmap; main risks are mapping/refcount complexity and coherence subtleties around `map_wc` vs `wb_mmap`.
