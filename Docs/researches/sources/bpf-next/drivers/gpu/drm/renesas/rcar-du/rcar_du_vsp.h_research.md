# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_vsp.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_vsp.h`
- Purpose: declares the DU/VSP integration types and public entry points, including per-plane wrapper state and optional stub implementations.
- Important symbols: `struct rcar_du_vsp`, `struct rcar_du_vsp_plane`, and `struct rcar_du_vsp_plane_state` with cached `format` and `sg_tables[3]`; conversion helpers `to_rcar_vsp_plane()` and `to_rcar_vsp_plane_state()`.
- Dependencies/configuration: gated by `CONFIG_DRM_RCAR_VSP`; disabled builds get inline `-ENXIO`/no-op stubs so callers can compile unconditionally.
- Integration role: shared contract between DU CRTC/writeback code and the VSP implementation file.
- Risks: plane state owns mapped SG tables but the header alone does not signal the prepare/cleanup discipline; misuse would leak DMA mappings.
- Study notes: the header is small, but the presence of SG tables in plane state is the key design choice to remember.
