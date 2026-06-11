# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_stolen_mgr.c

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_stolen_mgr.c`
- Purpose: implements the TTM manager for “stolen” memory, including platform-specific stolen-memory discovery and CPU/I/O mapping rules.
- Important symbols: `struct xe_ttm_stolen_mgr` extends `xe_ttm_vram_mgr`; detection helpers split by topology (`detect_bar2_dgfx`, `detect_bar2_integrated`, `detect_stolen`), `xe_ttm_stolen_mgr_init()` initializes the manager, and reserve/offset helpers expose BAR/GGTT-backed CPU access (`xe_ttm_stolen_io_mem_reserve`, `xe_ttm_stolen_io_offset`, `xe_ttm_stolen_gpu_offset`).
- Dependencies/integration: uses MMIO register reads (`STOLEN_RESERVED`, `DSMBASE`, `GGC`, `GSCPSMI_BASE`), PCI BAR info, VRAM region helpers, TTM manager registration, and GGTT addresses. It layers on top of `__xe_ttm_vram_mgr_init()` with `XE_PL_STOLEN`.
- Risks/study notes: platform branching is subtle and hardware-version dependent; WOPCM and possible BIOS-reserved GSCPSMI regions are carved out of DSM, and some older integrated platforms cannot be CPU-accessed directly and must fall back through GGTT. CPU mapping support is intentionally all-or-nothing for visible stolen memory.
