# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_conversion.c

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_conversion.c`
- Purpose: transitional conversion helper from generic `drm_device` to `intel_display *`.
- Important symbols/configuration: `__drm_to_display()` uses `container_of()` on `struct __intel_generic_device`.
- Dependencies: includes `drm/intel/display_member.h` and `intel_display_conversion.h`; depends on a shared struct-layout contract between `drm_i915_private`, `xe_device`, and `__intel_generic_device`.
- Integration role: provides a common path for display code that wants `intel_display` from a DRM device without hardcoding driver-private types.
- Risks: explicitly relies on relative member offsets across different device structs; if those layouts drift, this becomes ABI-like breakage inside the kernel. The comment points to static assertions as the guard.
- Study notes: this file is tiny but important for i915/xe code sharing; the real safety story lives in the referenced static assertions.
