# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gtt_view_types.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gtt_view_types.h`
Purpose and integration: binary layout definitions for alternate GTT views used when a GEM object is mapped partially, rotated, or remapped.

Important symbols/config: packed structs `intel_remapped_plane_info`, `intel_rotation_info`, `intel_partial_info`, `intel_remapped_info`; enum `i915_gtt_view_type` uses the `sizeof()` of the payload structs as discriminants; `struct i915_gtt_view` stores the type plus union payload.

Risks and study notes: this is ABI/binary-layout sensitive. The use of `__packed` and the comment “Members need to contain no holes/padding” matter because view identity depends on exact layout/size. The enum values are not arbitrary integers; they encode payload size.
