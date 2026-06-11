# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_plane.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_plane.c`
Purpose: primary and cursor plane implementation for Loongson, including supported formats/modifiers, framebuffer pin/unpin, primary plane scanout programming, cursor programming, async cursor update support, and per-chip hardware-op tables. Important symbols are `lsdc_plane_prepare_fb`, `lsdc_primary_atomic_update`, the cursor atomic helper sets, and the `lsdc_primary_plane_hw_ops` / `ls7a1000_cursor_hw_ops` / `ls7a2000_cursor_hw_ops` tables. Risks/study notes: `lsdc_cursor_plane_atomic_async_update()` assigns `new_fb = plane->state->fb` instead of the new state’s FB, which makes the BO-address update logic suspicious; this file is otherwise the core bridge from DRM plane state to hardware scanout registers.
