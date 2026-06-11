# Research: sources/bpf-next/include/drm/bridge/samsung-dsim.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/bridge/samsung-dsim.h`
- Purpose: public internal header for Samsung/Exynos/i.MX Samsung-DSIM host drivers, exposing controller state structures, SoC capability tables, and probe/remove/PM entry points.
- Important symbols: `samsung_dsim` is the live device state container; it embeds `mipi_dsi_host`, `drm_bridge`, clocks/regulators/PHY/GPIO handles, mode/rate fields, transfer queue state, and platform/driver data pointers. `samsung_dsim_driver_data` encodes large SoC register/capability differences via offsets, feature bits, and PLL limits. `samsung_dsim_host_ops` abstracts host registration and panel attach/detach.
- Dependencies/integration: pulls in GPIO, regulator, DRM bridge/MIPI DSI/OF helpers, IRQ return type, clocks, PHY, and completion/list/spinlock primitives from the kernel.
- Risks: `state` is a bitmask with several lifecycle flags; incorrect transitions can break command-vs-video mode behavior. The transfer structure suggests asynchronous FIFO/protocol handling with concurrency around `transfer_list`. Capability data is highly hardware-specific and easy to mismatch to `hw_type`.
- Study notes: start with `samsung_dsim` field groups: bus-facing objects, hardware resources, negotiated link settings, synchronization, then SoC description. `samsung_dsim_hw_is_exynos()` is a quick clue for conditional behavior split.
