# Research: sources/bpf-next/drivers/usb/core/notify.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/notify.c`
- Purpose: tiny USB-wide notifier hub for bus/device add/remove events.
- Important symbols: `usb_register_notify()`, `usb_unregister_notify()`, and internal dispatchers `usb_notify_add_device()`, `usb_notify_remove_device()`, `usb_notify_add_bus()`, `usb_notify_remove_bus()`.
- Dependencies: uses a `BLOCKING_NOTIFIER_HEAD`, so callbacks run in a blocking notifier chain context rather than atomic context.
- Integration role: lets other subsystems observe usbcore topology changes without direct hooks into enumeration code.
- Risks: notifier consumers must tolerate callback ordering and shared callback context; this file provides no filtering or lifetime guarantees beyond normal notifier-chain behavior.
- Study notes: event types are the `USB_DEVICE_*` and `USB_BUS_*` codes passed as the notifier action value.
