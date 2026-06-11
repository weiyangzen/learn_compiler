# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor.h

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor.h`
- Purpose: cursor-plane public interface for creation, delayed unpin work, and mode-config initialization.
- Important symbols: `intel_cursor_plane_create()`, `intel_cursor_unpin_work()`, `intel_cursor_mode_config_init()`.
- Dependencies: forward declarations only, keeping call sites decoupled from cursor implementation details.
- Integration role: used by display bring-up and plane management code to instantiate cursor planes and configure cursor size limits.
- Risks: minimal; this header is a thin API surface.
- Study notes: the exported surface is intentionally small, so most cursor behavior is internal to `intel_cursor.c`.
