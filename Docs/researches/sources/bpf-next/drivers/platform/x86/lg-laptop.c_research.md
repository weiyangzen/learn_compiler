# Research: sources/bpf-next/drivers/platform/x86/lg-laptop.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lg-laptop.c`
- Purpose: Large LG Gram platform driver handling ACPI/WMI hotkeys, LEDs, sysfs platform features, battery charge limits, and a custom ACPI opregion.
- Important symbols: `lg_wmab()`, `lg_wmbb()`, `ggov()`, WMI GUIDs, sysfs attributes like `fan_mode`, `usb_charge`, `reader_mode`, `fn_lock`, battery threshold hooks, LED helpers, address-space handler functions.
- Dependencies/integration: Uses ACPI methods, WMI notify handlers, sparse-keymap/input, LED class, power-supply battery hooks, platform device creation, and custom ACPI address-space installation.
- Behavior details: Feature control is split between legacy WMAB and newer WMBB calls. The driver creates a synthetic platform device, optional LED classdevs, a WMI hotkey input device, and per-battery sysfs attributes. The opregion handler logs or acknowledges firmware accesses instead of implementing a large shared-memory protocol.
- Risks: Some protocol parsing is fragile and based on magic offsets in returned buffers. Product-name parsing drives `battery_limit_use_wmbb`; that heuristic can misclassify unknown naming schemes. Global singleton state (`pf_device`, `wmi_input_dev`) means the driver is not structured for multiple instances.
- Study notes: This file mixes several subsystems and hardware generations; separating “transport helpers” from “feature exports” is useful when reading it.
