# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt_defs.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt_defs.h`
Defines the VBT binary schema used by DSI code: sequence IDs, sequence element IDs, `struct mipi_config`, and `struct mipi_pps_data`. This file is effectively a firmware/BIOS ABI contract with packed bitfields and version-dependent semantics, so correctness depends on matching the VBT layout exactly; note the explicit comment that spec naming for assert/deassert reset is inverted.
