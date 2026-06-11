# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_ttm.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_ttm.c`
- TTM backend and memory-manager glue for QXL VRAM and surface RAM.
- Important symbols: `qxl_ttm_init()/fini()`, `qxl_ttm_io_mem_reserve()`, `qxl_bo_move()`, `qxl_bo_move_notify()`, `qxl_ttm_debugfs_init()`.
- Dependencies: TTM device/range manager APIs, QXL BO/domain helpers, and eviction callbacks that interact with surface teardown.
- Integration role: defines how QXL BOs live in system memory, VRAM (`TTM_PL_VRAM`), or surface RAM (`TTM_PL_PRIV`) and how they move between them.
- Risks/study notes: moving a surface-memory BO triggers `qxl_surface_evict()` before relocation; IO memory reservations expose BAR-backed offsets for mmap/vmap users; initialization sizes VRAM heap from `rom->ram_header_offset`, not the full BAR.
