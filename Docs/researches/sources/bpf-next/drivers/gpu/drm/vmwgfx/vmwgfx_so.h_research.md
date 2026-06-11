# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_so.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_so.h`
- Purpose: shared declarations for vmwgfx “state object” and view tracking, including enum typing for shader/resource/render/depth/UA views and DX state objects.
- Important symbols: `enum vmw_view_type`, `enum vmw_so_type`, `union vmw_view_destroy`, `vmw_view_cmd_to_type()`, `vmw_so_cmd_to_type()`, and the `vmw_view_*` lifecycle APIs exported to `vmwgfx_so.c`.
- Dependencies/integration: tightly coupled to SVGA3D command IDs and cotable types (`SVGA_3D_CMD_*`, `SVGACOTableType`), plus vmwgfx resource/command-buffer managers; it is the type bridge used when parsing command streams into resource-manager operations.
- Risks/study notes: `vmw_view_cmd_to_type()` assumes a specific command-ID layout with special cases for UA and V2 depth-stencil; `union vmw_view_destroy` relies on all destroy payloads being a single `u32`-sized ID, with compile-time asserts mentioned but not shown here.
