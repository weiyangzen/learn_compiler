# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_stolen_mgr.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_stolen_mgr.h`
- Purpose: public interface for stolen-memory management.
- Important symbols: init, I/O reservation, “needs GGTT fallback” query, per-BO I/O offset, and GPU base offset accessors.
- Dependencies/integration: bridges BO/TTM callers to the stolen manager implementation without exposing the private manager struct.
- Risks/study notes: callers must honor the CPU-access path split; `xe_ttm_stolen_io_mem_reserve()` can fail on unsupported mappings.
