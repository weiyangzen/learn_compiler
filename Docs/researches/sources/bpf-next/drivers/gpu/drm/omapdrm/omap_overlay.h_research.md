# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_overlay.h

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_overlay.h`
- Purpose: declarations and data structure for overlay objects.
- Important symbols: `struct omap_hw_overlay { idx, name, id, caps; }`, init/destroy/assign/release/update APIs.
- Dependencies: OMAP types like `enum omap_plane_id` and `enum omap_overlay_caps` must come from included driver headers.
- Integration role: header defines the hardware-overlay abstraction consumed by plane state code.
- Risks: no ownership annotations; overlay pointers stored in plane state remain valid only while `priv->overlays[]` lifetime holds.
- Study notes: the `idx` field is the lookup key into global overlay maps and is distinct from hardware `id`.
