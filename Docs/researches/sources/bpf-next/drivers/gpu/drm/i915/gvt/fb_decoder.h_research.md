# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/fb_decoder.h

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/fb_decoder.h`
- Purpose: provides register-field masks/shifts and the decoded framebuffer/cursor data structures exported by `fb_decoder.c`.
- Important symbols: `_PIPE_*`, `_PRI_PLANE_*`, `_CURSOR_*`, and sprite-related masks; enums `GVT_FB_EVENT` and `DDI_PORT`; structs `intel_vgpu_primary_plane_format`, `intel_vgpu_sprite_plane_format`, and `intel_vgpu_cursor_plane_format`.
- Dependencies: only `linux/types.h` and a forward declaration of `struct intel_vgpu`.
- Integration role: serves as the interface between low-level register decoding and consumers that need normalized surface metadata.
- Risks: sprite-related constants and struct are present, but the visible implementation only decodes primary and cursor planes; consumers must not assume sprite decoding exists from this subset alone.
- Study notes: this header is mostly schema; the struct fields map directly to values populated in `fb_decoder.c`, including both guest GM addresses and translated GPAs.
