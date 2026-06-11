# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_acpi.c

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_acpi.c`
ACPI integration for Optimus/DSM, switcheroo, ACPI EDID, and ACPI video backlight registration. It detects NVIDIA-specific DSM GUIDs, probes display-class PCI devices for mux/Optimus support, registers/unregisters a `vga_switcheroo_handler`, issues Optimus powerdown DSM calls, and provides ACPI helpers for panel EDID/backlight policy. Dependencies include PCI, ACPI, MXM WMI, VGA switcheroo, DRM EDID, and ACPI video; integration role is platform firmware coordination on laptops. Risks are platform-specific `_DSM` behavior, GUID/version assumptions, and the fallback split between mux DSM, Optimus DSM, and PR3 power resources.
