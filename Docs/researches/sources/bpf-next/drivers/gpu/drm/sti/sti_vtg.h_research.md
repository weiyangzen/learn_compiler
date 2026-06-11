# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_vtg.h

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_vtg.h`
- Purpose: public interface for the STI VTG block.
- Important symbols: event IDs `VTG_TOP_FIELD_EVENT` / `VTG_BOTTOM_FIELD_EVENT`, sync output IDs `VTG_SYNC_ID_*`, opaque `struct sti_vtg`, and exported helpers for config, notifier registration, and timing math.
- Dependencies: forward declarations only; consumers need DRM mode/CRTC and notifier types.
- Integration role: provides the small ABI between the VTG driver and the rest of the STI DRM pipeline.
- Risks: API exposes `struct drm_display_mode` by value in `sti_vtg_get_line_number()` / `sti_vtg_get_pixel_number()`, which is stable here but slightly unusual compared with pointer-based kernel helpers.
- Study notes: header confirms that event delivery is notifier-based, not DRM-vblank based.
