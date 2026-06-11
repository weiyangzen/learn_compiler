# Research: sources/bpf-next/drivers/usb/misc/trancevibrator.c

Source group: `group-003444-eb5d045544b5`
Grouped report: `Docs/researches/groups/group-003444-eb5d045544b5_research.md`

## `sources/bpf-next/drivers/usb/misc/trancevibrator.c`
- Purpose: minimal USB driver for the PlayStation 2 Trance Vibrator, exposing one writable sysfs knob for motor speed.
- Important symbols: `struct trancevibrator` stores `udev` and cached `speed`; `DEVICE_ATTR_RW(speed)` defines the interface; `speed_store()` clamps input to `[0,255]` and sends USB vendor control request `0x01`.
- Userspace interface: sysfs attribute `speed` under the USB interface device. `speed_show()` returns cached state; `speed_store()` updates hardware and rolls back the cache on transfer failure.
- Dependencies/integration: pure USB misc driver with `usb_control_msg()` on endpoint 0; no char device, no URBs, no PM logic. Probe only allocates state and binds it to interface data.
- Risks: no explicit locking around `speed`; concurrent sysfs writes could race on the cached value. The driver assumes the vendor request is synchronous enough that a simple cache rollback is sufficient.
- Study notes: useful as a very small example of a sysfs-only USB function driver. The main behavior is the `usb_control_msg()` request shape: vendor request, `USB_DIR_OUT | USB_TYPE_VENDOR | USB_RECIP_OTHER`, value = speed.
