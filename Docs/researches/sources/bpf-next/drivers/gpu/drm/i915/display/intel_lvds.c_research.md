# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_lvds.c

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_lvds.c`
Purpose: legacy LVDS panel support, including connector/encoder creation, fixed-mode discovery, PPS/panel-power sequencing, mode validation, dual-link detection, and enable/disable hooks across GMCH/PCH-split generations. Important symbols: `struct intel_lvds_encoder`, `intel_lvds_pps_get_hw_state()/init_hw()`, modeset hooks `intel_pre_enable_lvds()/intel_enable_lvds()/intel_disable_lvds()`, `intel_lvds_compute_config()` enforcing RGB and panel-fit constraints, and `intel_lvds_init()` which performs VBT/DDC/current-hardware based discovery. Dependencies: panel/backlight/PFIT/PPS helpers, GMBUS/DDC EDID, VBT, DMI quirks, link-bpp helper for PCH split, ACPI/button includes, and general DRM encoder/connector helpers. Integration role: complete LVDS output implementation for older integrated panels. Risks/study notes: many platform/DMI quirks exist because firmware often misreports LVDS presence or dual-link status; PPS timing fallback only exists for old gens; discovery order matters a lot (EDID, VBT, then “currently enabled”); this path is heavily legacy and uses both BIOS-preserved state and current register contents.
