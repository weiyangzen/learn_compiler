# Research: sources/bpf-next/include/linux/mfd/wm831x/gpio.h

Source group: `group-003781-a9985030d8a6`
Grouped report: `Docs/researches/groups/group-003781-a9985030d8a6_research.md`

## `sources/bpf-next/include/linux/mfd/wm831x/gpio.h`
- Purpose: WM831x GPIO control register field definitions.
- Important symbols: `WM831X_GPN_*` masks/shifts and pre-shifted pull-mode constants (`NONE`, `DOWN`, `UP`).
- Dependencies/integration: narrow companion header for GPIO/pinctrl-like WM831x code using the `GPIOx_CONTROL` registers defined in the core header.
- Risks: bit 7 is dual-named (`GPN_ENA` and `GPN_TRI`) to reflect context-dependent meaning, so callers must apply the right interpretation for the configured mode/variant.
- Study notes: this file is intentionally small; it exists to avoid duplicating GPIO field encodings across WM831x drivers.
