# Research: sources/bpf-next/drivers/gpu/drm/bridge/megachips-stdpxxxx-ge-b850v3-fw.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/megachips-stdpxxxx-ge-b850v3-fw.c`
- Purpose: composite driver for GE B850v3 firmware, spanning two physical MegaChips devices: STDP4028 for HPD/link status and STDP2690 for EDID.
- Important symbols/config: a single global `ge_b850v3_lvds_ptr` and global mutex combine two independent I2C client probes into one logical DRM bridge/connector. STDP4028 register constants drive IRQ and link-state handling.
- Core flow: each I2C probe stores its client in the shared object; registration only happens once both devices are present. The resulting DRM bridge supports detect and EDID, and optionally creates its own DisplayPort connector if attach flags require it.
- Dependencies/integration: raw SMBus/I2C transactions rather than regmap; DRM bridge plus explicit connector; threaded IRQ from STDP4028 triggers `drm_kms_helper_hotplug_event()`.
- Risks: global singleton design means only one such bridge assembly can exist; error handling is thin; `stdp2690_read_block()` returns `-1` on transfer failure instead of a kernel errno. Lifetime coordination between the two I2C drivers is fragile.
- Study notes: this file is mostly coordination glue for split hardware ownership. The actual video pipeline is firmware-managed and opaque to the driver.
