# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_map.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_map.h`
- Purpose: wraps `iosys_map` memory access with Xe-specific memory-access assertions.
- Key symbols: `xe_map_memcpy_to/from`, `xe_map_memset`, `xe_map_read32`, `xe_map_write32`, and typed `xe_map_rd/wr` helpers.
- Dependencies/configuration: every helper calls `xe_device_assert_mem_access(xe)` before touching shared memory, covering sysmem and VRAM mappings.
- Integration role: provides a common “safe” access layer for BO-backed structures like LRCs and LMTTs, especially where dGFX runtime power state matters.
- Risks/study notes: direct `xe_map_write32()` uses a plain store for non-I/O memory; correctness depends on surrounding code handling any needed ordering/visibility.
