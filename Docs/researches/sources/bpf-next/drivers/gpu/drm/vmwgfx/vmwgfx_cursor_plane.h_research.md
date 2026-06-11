# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cursor_plane.h

Source group: `group-001826-ab0c511ee667`
Grouped report: `Docs/researches/groups/group-001826-ab0c511ee667_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cursor_plane.h`
- Purpose: public cursor-plane definitions shared by vmwgfx cursor KMS code.
- Important symbols:
  - `vmw_cursor_plane_formats[]`: only `DRM_FORMAT_ARGB8888` is accepted for cursor planes.
  - `enum vmw_cursor_update_type`: explicit state machine for `NONE`, `LEGACY`, `GB_ONLY`, `MOB`.
  - `struct vmw_cursor_plane_state`: stores update mode, cached MOB pointer, and legacy hotspot/id tracking.
  - `struct vmw_cursor_plane`: DRM plane wrapper plus three-entry MOB reuse cache.
  - `vmw_plane_to_vcp()`: container helper.
- Dependencies:
  - Pulls in DRM plane/file headers, fourcc definitions, and SVGA command definitions.
  - Forward-declares `vmw_surface_metadata`, BO, surface, and TTM types to avoid heavy coupling.
- Integration role:
  - Defines the state carried between `prepare_fb`, `atomic_check`, `atomic_update`, and cleanup in the implementation file.
- Risks:
  - Prototype mismatch is visible: header declares `vmw_cursor_cmd_dma_snoop(...)`, while implementation provides `vmw_kms_cursor_snoop(...)`; this suggests stale API surface or unused declaration drift.
  - `changed` and `surface_changed` fields exist in `vmw_cursor_plane_state` but are not used in the visible implementation, which may indicate incomplete cleanup or future/planned state tracking.
- Study notes:
  - Pair this header with the embedded cursor-related fields inside the broader plane state type defined elsewhere; this file only provides the cursor-specific slice.
