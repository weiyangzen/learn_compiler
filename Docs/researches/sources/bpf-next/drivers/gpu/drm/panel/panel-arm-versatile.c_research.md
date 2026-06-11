# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-arm-versatile.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-arm-versatile.c`
- Purpose: platform DRM panel driver for autodetected ARM Versatile/RealView TFT daughterboard panels.
- Important symbols: `struct versatile_panel_type` lookup table keyed by `SYS_CLCD` ID bits; `versatile_panel_probe()` reads syscon register, identifies the panel, and optionally finds an IB2 syscon to control backlight/shutdown bits.
- Dependencies: syscon/regmap, platform bus, DRM panel core, display mode helpers.
- Integration role: bridges board-level panel autodetection into a standard DRM panel with one preferred mode and optional IB2 power control.
- Risks: unsupported or VGA IDs cause `-ENODEV`; probe depends on parent `of_node` syscon wiring. Only IB2 panels get explicit enable/disable sequencing.
- Study notes: unlike most panel drivers here, no regulators or GPIOs are managed directly; panel identity comes from system controller straps.
