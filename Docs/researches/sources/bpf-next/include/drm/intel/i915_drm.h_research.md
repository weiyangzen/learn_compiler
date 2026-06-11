# Research: sources/bpf-next/include/drm/intel/i915_drm.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/i915_drm.h`
Legacy low-level Intel graphics header exposing IPS helper prototypes and PCI config-space/stolen-memory register definitions (`SNB_GMCH_CTRL`, `I830_GMCH_CTRL`, `INTEL_BSM`, TSEG bits, etc.). It depends on base Linux types plus an externally defined `intel_graphics_stolen_res`, and integrates into early platform probing and stolen-memory sizing; the main risk is generation-specific mask/shift reuse, where a wrong register family yields incorrect aperture or stolen-memory calculations.
