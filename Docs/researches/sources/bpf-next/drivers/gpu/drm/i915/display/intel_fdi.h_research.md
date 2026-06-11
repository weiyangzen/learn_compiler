# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi.h`
Public header for FDI config, training, PLL control, and state assertions. Important symbols: compute/check helpers, normal/manual training entry points, HSW FDI-over-DDI helpers, and underrun-style assertion utilities. Study note: there is a duplicated `struct intel_display;` forward declaration, but otherwise this is a straightforward API header.
