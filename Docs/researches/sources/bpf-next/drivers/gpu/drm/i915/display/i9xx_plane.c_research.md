# Research: sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane.c

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane.c`
- Purpose: primary-plane implementation for pre-SKL Intel display engines, covering format support, surface validation, register programming, async flips, initial state readout, and plane object construction.
- Important symbols/configuration: platform-specific format lists (`i8xx_primary_formats`, `ivb_primary_formats`, `i965_primary_formats`, `vlv_primary_formats`), modifier support checks, `i9xx_plane_ctl()`, `i9xx_check_plane_surface()`, `i9xx_plane_check()`, update/disable paths, async flip handlers, stride/alignment calculators, `intel_primary_plane_create()`, and initial state helpers `i9xx_get_initial_plane_config()` / `i9xx_fixup_initial_plane_config()`.
- Dependencies: broad integration with framebuffer helpers, plane/core atomic helpers, MMIO access, FBC, frontbuffer tracking, sprite/clipping helpers, VT-d workaround detection, IRQ flip-done plumbing, and format/modifier metadata.
- Integration role: constructs the DRM primary plane object and fills the platform-specific function table for register programming, alignment/stride rules, async flips, state capture, and error capture.
- Risks: many hardware-generation quirks are encoded as branching policy: tiled-surface offset adjustment, 64bpp width limits, rotation/reflection special cases, FBC plane-to-pipe remapping on gen2/3, and async-flip restrictions to X-tiled surfaces. Small changes can easily break only one generation.
- Study notes: `intel_primary_plane_create()` is the map of capabilities; `i9xx_check_plane_surface()` is the main validation path; `i9xx_plane_update_arm()` shows the actual register programming model.
