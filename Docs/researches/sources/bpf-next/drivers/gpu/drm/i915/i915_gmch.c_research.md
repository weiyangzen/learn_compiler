# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gmch.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gmch.c`
Purpose and integration: legacy GMCH/MCHBAR setup helpers used during MMIO probe. It finds the host bridge, ensures the MCHBAR resource exists/enabled, and tears it down later if the driver enabled it.

Important symbols/config: `i915_gmch_bridge_setup()` locates bus 0 slot 0 bridge and registers a managed release action; `intel_alloc_mchbar_resource()` reads/writes PCI config space and allocates BAR space if firmware/PNP did not reserve it; `i915_gmch_bar_setup()` enables MCHBAR when needed except on VLV/CHV; `i915_gmch_bar_teardown()` disables/release-resources if the driver claimed them.

Risks and study notes: this is legacy chipset plumbing with direct PCI config mutations. `mchbar_need_disable` is the key ownership flag preventing the driver from undoing firmware-owned configuration. Resource behavior is platform-specific via `IS_I915G/GM`, `GRAPHICS_VER()`, and PNP reservation checks.
