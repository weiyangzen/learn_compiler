# Research: sources/bpf-next/drivers/platform/x86/eeepc-laptop.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/eeepc-laptop.c`
Purpose: large Asus Eee PC ACPI extras driver covering vendor backlight, hwmon fan control, rfkill/hotplug, touchpad LED, custom sysfs knobs, and hotkey input. Important symbols are `struct eeepc_laptop`, the ACPI method tables `cm_getv/cm_setv`, platform sysfs attribute generators, rfkill/hotplug machinery, hwmon EC register access, and the ACPI notify path that multiplexes brightness and key events. Dependencies are broad: ACPI, platform devices, backlight, hwmon, rfkill, PCI hotplug, LED, input, DMI quirks, and EC access. Integration role: one ACPI-matched platform driver creates a synthetic platform device used as parent for all subfeatures, while a second plain platform driver exists for PM callbacks on that synthetic device. Risks/study notes: this is older-style monolithic code with many global ACPI object assumptions; model-specific DMI blacklists are important for CPU frequency and WLAN hotplug safety; the rfkill implementation can rescan/remove PCI devices, so incorrect firmware state can be disruptive; vendor backlight is only registered when ACPI backlight policy selects it.
