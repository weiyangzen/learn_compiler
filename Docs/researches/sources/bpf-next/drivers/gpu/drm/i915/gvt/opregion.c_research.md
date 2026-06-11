# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/opregion.c

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/opregion.c`
Purpose: emulates Intel graphics OpRegion/VBT for guests and handles a limited subset of guest SWSCI OpRegion requests.

Important symbols/configuration: `virt_vbt_generation()` builds a synthetic VBT with four DP child devices; `intel_vgpu_init_opregion()`, `intel_vgpu_opregion_base_write_handler()`, `intel_vgpu_clean_opregion()`, `intel_vgpu_emulate_opregion_request()`. Constants come from `reg.h` (`INTEL_GVT_OPREGION_*`, SWSCI bits).

Dependencies/integration: depends on GVT guest GPA read/write helpers, PCI config SWSCI/opregion base handling elsewhere, and display VBT structures from `intel_vbt_defs.h`. `kvmgt.c` later exposes the prepared opregion via a VFIO vendor region.

Risks: intentionally narrow emulation. Runtime services beyond capability queries are logged as unsupported and return generic failure. VBT contents are hardcoded for DP-only virtual connectors and an old BDB version; guest assumptions outside that model may break. The comment about forcing CLID to “OPEN” indicates compatibility hacks.

Study notes: separate the two roles: static opregion/VBT memory image construction and dynamic SWSCI request emulation. Only the former is rich; the latter mostly accepts capability queries and rejects runtime behavior.
