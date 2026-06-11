# Research: sources/bpf-next/drivers/platform/x86/apple-gmux.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/apple-gmux.c`
- Purpose: full Apple gmux driver covering low-level port/MMIO access, backlight control, GPU display/DDC/external-port switching, discrete-GPU power control, ACPI interrupt handling, and debugfs port access.
- Important symbols: central state `struct apple_gmux_data`; transport config table `struct apple_gmux_config` with PIO/indexed/MMIO variants; read/write frontends `gmux_read8/32()` and `gmux_write8/32()`; switcheroo handlers; backlight ops; ACPI notify path `gmux_notify_handler()`.
- Dependencies: PNP/ACPI resource discovery, port I/O and MMIO, backlight subsystem, `vga_switcheroo`, PCI/Thunderbolt detection, debugfs, Apple gmux register definitions from `<linux/apple-gmux.h>`.
- Integration role: this is the Linux bridge between Apple’s gmux hardware/firmware and higher-level graphics management. It exposes backlight, powers the discrete GPU, steers panel/DDC/external routing, and registers as the `vga_switcheroo` handler used by GPU drivers.
- Risks: large amount of hardware-specific sequencing and polling timeouts; singleton global `apple_gmux_data` prevents multiple instances; debugfs permits arbitrary register reads/writes; MMIO interrupt clearing depends on an ACPI quirk (`GMSP(0)`), so behavior is firmware-sensitive.
- Study notes: the file is organized by transport type first, then higher-level functions. Pre-retina models use direct switchable DDC; retina/T2 paths use indexed or MMIO access and different switcheroo flags (`VGA_SWITCHEROO_NEEDS_EDP_CONFIG`).
