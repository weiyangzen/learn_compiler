# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_vga_bmc.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_vga_bmc.c`
Purpose: VGA output setup for BMC-backed devices, including BMC scanout synchronization and connector behavior that remains logically connected without EDID. Important symbols: encoder atomic enable/disable/check hooks, BMC-aware `get_modes` and `detect_ctx`, and `mgag200_vga_bmc_output_init()`. Dependencies/integration: calls `mgag200_bmc_stop_scanout()/start_scanout()`, stamps `set_vidrst` into `mgag200_crtc_state`, and still uses the shared DDC adapter. Risks/study notes: connector detect always returns connected, with fallback modes if EDID is absent; that is deliberate for remote-management hardware but changes hotplug semantics.
