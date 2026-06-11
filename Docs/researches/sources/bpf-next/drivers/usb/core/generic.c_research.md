# Research: sources/bpf-next/drivers/usb/core/generic.c

Source group: `group-003403-6ad31000e2bc`
Grouped report: `Docs/researches/groups/group-003403-6ad31000e2bc_research.md`

## `sources/bpf-next/drivers/usb/core/generic.c`
Purpose: implements the generic USB device driver (`usb_generic_driver`) for whole-device handling, mainly configuration selection, device-level bind fallback, and generic PM over root/non-root ports.

Important symbols/configuration:
- Descriptor classifiers: `is_rndis()`, `is_activesync()`, `is_audio()`, `is_uac3_config()`.
- Configuration chooser: `usb_choose_configuration()`.
  - Rejects configs exceeding `udev->bus_mA`.
  - Special-cases audio/UAC3 preference.
  - Skips Microsoft RNDIS/ActiveSync-first configs unless host support is built.
  - Prefers non-vendor-specific interface classes, else first viable config.
- Generic-device matching: `usb_generic_driver_match()`, `__check_for_non_generic_match()`.
- Generic device lifecycle: `usb_generic_driver_probe()`, `usb_generic_driver_disconnect()`.
- PM under `CONFIG_PM`: `usb_generic_driver_suspend()`, `usb_generic_driver_resume()`.
- Global driver object: `struct usb_device_driver usb_generic_driver`.

Dependencies:
- Device-level APIs from usbcore: `usb_set_configuration()`, `usb_notify_add_device()`, `usb_notify_remove_device()`, `usb_port_suspend()/resume()`, `hcd_bus_suspend()/resume()`, `usbfs_notify_*()`.
- Build-time config checks for RNDIS host support.

Integration role:
- Acts as the fallback/default device driver used when no specialized device driver claims the device.
- Device-level probe primarily selects and sets a configuration so interface drivers can then bind to interfaces.

Risks:
- Configuration heuristics are policy-heavy and intentionally imperfect; bad descriptors or unusual config ordering can change binding behavior.
- `use_generic_driver` interacts with deferred reprobe logic from `driver.c`.
- PM behavior differs for root hubs vs non-root devices and USB2 vs USB3 freeze/prethaw handling.

Study notes:
- This file explains why many USB devices “just work” without a dedicated whole-device driver.
- `usb_choose_configuration()` is the main policy function worth studying closely.
