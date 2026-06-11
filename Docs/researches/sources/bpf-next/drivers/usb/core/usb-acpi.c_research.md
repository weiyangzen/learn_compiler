# Research: sources/bpf-next/drivers/usb/core/usb-acpi.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/usb-acpi.c`
- Purpose: ACPI companion discovery and USB-specific ACPI policy helpers for ports/devices, including power control, port topology metadata, USB4 devlinks, and LPM capability overrides.
- Important symbols: `usb_acpi_power_manageable()`, `usb_acpi_port_lpm_incapable()`, `usb_acpi_set_power_state()`, companion lookup helpers for ports/devices, `usb_acpi_add_usb4_devlink()`, `usb_acpi_register()/unregister()`.
- Dependencies: ACPI core, hub/port structures, root-hub raw-port mapping, `_UPC`, `_PLD`, `_DSM`, firmware-node references, and device links. The `_DSM` UUID `ce2ee385-00e6-48cb-9f05-2edb927c4899` function 5 disables USB3 U1/U2 for a port.
- Integration role: maps USB topology onto firmware-described objects so usbcore can inherit platform power policy, port visibility/connectability, and dependency ordering for tunneled USB3 over USB4.
- Risks: companion lookup intentionally does not handle per-interface ACPI companions for composite-device functions; `_UPC/_PLD/_DSM` data may be absent or malformed, producing fallback behavior; USB4 devlink creation is only attempted for tunneled superspeed devices directly under a root hub.
- Study notes: `port_dev->location` is treated as opaque outside this file except for nonzero validity; connect type is derived from `_UPC` connectability plus `_PLD` user visibility.
