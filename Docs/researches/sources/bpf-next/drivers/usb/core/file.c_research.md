# Research: sources/bpf-next/drivers/usb/core/file.c

Source group: `group-003403-6ad31000e2bc`
Grouped report: `Docs/researches/groups/group-003403-6ad31000e2bc_research.md`

## `sources/bpf-next/drivers/usb/core/file.c`
Purpose: manages the USB major character device, interface minor allocation, and creation of `/dev` nodes for USB class drivers using `usb_register_dev()`.

Important symbols/configuration:
- Global minor table: `usb_minors[MAX_USB_MINORS]` protected by `minor_rwsem`.
- Indirection open path: `usb_open()` swaps in the per-minor `file_operations` with `replace_fops()` and then delegates to the driver’s `open`.
- Character-device registration: `usb_major_init()`, `usb_major_cleanup()`.
- Sysfs/devtmpfs class: `const struct class usbmisc_class`, `usb_devnode()`.
- Driver-facing API: `usb_register_dev()`, `usb_deregister_dev()`.
- `CONFIG_USB_DYNAMIC_MINORS` changes allocation policy to pack from minor 0 instead of honoring `minor_base`.

Dependencies:
- Linux char-device core: `register_chrdev()`, `unregister_chrdev()`.
- Device core: `device_create()`, `device_destroy()`.
- USB interface state: `intf->minor`, `intf->usb_dev`.

Integration role:
- Lets interface drivers expose character devices under the shared USB major without each driver managing major/minor plumbing.
- Bridges usbcore interface objects to userspace-accessible device nodes and class metadata.

Risks:
- Minor allocation is global and capped at 256.
- Failure after reserving a minor must roll back `usb_minors[]` and `intf->minor`.
- `usb_open()` assumes the minor table entry is the authoritative dispatch source; stale entries would misroute opens.

Study notes:
- This is the legacy/shared char-device path for USB class drivers, not generic USB device access like `usbfs`.
- Useful to pair with drivers calling `usb_register_dev()` in probe/disconnect.
