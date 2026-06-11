# Research: sources/bpf-next/drivers/platform/surface/surface_hotplug.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_hotplug.c`
- Purpose: Surface Book hot-plug bridge for dGPU/base-related GPIO interrupts when the PCIe device is too deeply powered down to raise native hotplug signals.
- Important symbols: ACPI GPIO mappings (`shps_acpi_gpios`), DSM GUID/function enum, `shps_device` arrays for per-IRQ lock/GPIO/IRQ. `shps_dsm_notify_irq()` reads GPIO level and forwards it to firmware via `_DSM`.
- Integration role: platform driver for ACPI HID `MSHW0153`; on probe it binds ACPI GPIOs, requests threaded IRQs for supported DSM-backed interrupt types, then immediately syncs current state by issuing DSM notifications.
- Dependencies: ACPI `_DSM`, GPIO descriptor API, threaded IRQs, ACPI GPIO mapping support.
- Risks: IRQ type lookup in `shps_handle_irq()` is linear and assumes only its own registered IRQs arrive. DSM availability is per-interrupt and optional; unsupported base-presence handling on some models is intentionally skipped.
- Study notes: the main behavior is “GPIO edge -> DSM notification -> ACPI device-check elsewhere”; there is no direct PCI/hotplug logic here.
