# Research: sources/bpf-next/drivers/usb/core/usb.h

Source group: `group-003406-a66a9fd6335f`
Grouped report: `Docs/researches/groups/group-003406-a66a9fd6335f_research.md`

## `sources/bpf-next/drivers/usb/core/usb.h`
Purpose: internal header for `drivers/usb/core`, declaring cross-file usbcore entry points, internal types, and lightweight helpers for identifying USB device/interface/endpoint/port objects.

Important symbols/configuration:
- Declares internal sysfs, authorization, configuration, PM, hub, usbfs, ACPI, and notification hooks used across usbcore.
- `usb_get_max_power()` encodes the speed-dependent unit conversion for `bMaxPower`.
- `is_usb_device()`, `is_usb_interface()`, `is_usb_endpoint()`, `is_usb_port()`, `is_root_hub()` are inline type predicates used widely in the core.
- `CONFIG_PM` and `CONFIG_ACPI` control whether real implementations or no-op stubs are visible.

Dependencies/integration:
- Bridges `usb.c` with other core files by exposing `usb_device_type`, `usb_if_device_type`, `usb_generic_driver`, `usb_bus_type`, `usbmisc_class`, usbfs file ops, and PM helpers.
- Makes bus notifications, hub management, device authorization, and BOS/configuration logic callable without circular includes.

Risks:
- This header exposes many subsystem-internal functions; changes here ripple broadly through usbcore.
- The stubbed PM/ACPI helpers intentionally mask missing features at compile time, so behavior differences across configs are significant.

Study notes:
- Treat this as the internal contract for usbcore. It shows which responsibilities live outside `usb.c`, especially hub/configuration/PM separation.
- The presence of many `extern` hooks with config-specific stubs is a cue that behavior must be read alongside Kconfig/`CONFIG_*` state.
