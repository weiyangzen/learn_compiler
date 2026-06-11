# Research: sources/bpf-next/drivers/platform/chrome/cros_usbpd_notify.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_usbpd_notify.c`
- Purpose: distributes ChromeOS EC USB-PD related host events through a global blocking notifier chain, supporting both ACPI-notify and platform-event paths.
- Important symbols: exported `cros_usbpd_register_notify()` / `..._unregister_notify()`; `cros_usbpd_get_event_and_notify()` queries `EC_CMD_PD_HOST_EVENT_STATUS`; ACPI probe installs an ACPI notify handler on `GOOG0003`; platform probe registers on the EC core `event_notifier`.
- Dependencies/config: ACPI optional path, parent `cros_ec_dev`/`cros_ec_device`, host-event helpers, notifier chains.
- Integration role: common fan-out point for PD event consumers elsewhere in the kernel.
- Risks: sends event `0` to preserve behavior when EC pointer is unavailable; ACPI hierarchy assumptions around `GOOG0003` child of `GOOG0004` may defer probe; notifier payload is only the numeric event status.
- Study notes: two separate platform drivers are registered in module init so ACPI and non-ACPI topologies converge on the same notifier chain.
