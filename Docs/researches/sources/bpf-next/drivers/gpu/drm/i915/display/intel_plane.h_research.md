# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_plane.h

Source group: `group-001665-2e90f9be8e12`
Grouped report: `Docs/researches/groups/group-001665-2e90f9be8e12_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_plane.h`
- Purpose: public declaration surface for plane helpers used elsewhere in i915 display code.
- Important symbols/configuration: exposes allocation/state helpers, rate helpers (`intel_adjusted_rate`, `intel_plane_pixel_rate`, `intel_plane_data_rate`), commit helpers (`intel_plane_update_*`, `intel_crtc_planes_update_*`), validation helpers (`intel_plane_check_clipping`, `intel_plane_check_src_coordinates`), and atomic orchestration (`intel_plane_add_affected`, `intel_plane_atomic_check`).
- Dependencies: forward-declares DRM and i915 plane/CRTC/atomic structs to keep consumers decoupled from implementation details.
- Integration role: this header is the contract that lets per-platform plane code, CRTC code, and atomic code call into the common plane engine in `intel_plane.c`.
- Risks: interface is broad, so callers depend on subtle state preconditions from the implementation; unlocked/hardware-state helpers are easy to misuse without reading the `.c` flow. Minor maintainability signal: the parameter name `dsbx` in `intel_crtc_planes_update_arm()` differs from the implementation’s `dsb`.
- Study notes: pair this header with `intel_plane.c`; most exported functions correspond directly to one implementation block there.
