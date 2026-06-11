# Research: sources/bpf-next/drivers/usb/core/endpoint.c

Source group: `group-003403-6ad31000e2bc`
Grouped report: `Docs/researches/groups/group-003403-6ad31000e2bc_research.md`

## `sources/bpf-next/drivers/usb/core/endpoint.c`
Purpose: creates per-endpoint sysfs devices and read-only attributes exposing USB endpoint descriptor data.

Important symbols/configuration:
- Private wrapper object: `struct ep_device { desc, udev, dev }`.
- Attribute generator macro: `usb_ep_attr(...)` for raw descriptor fields.
- Human-readable attributes:
  - `wMaxPacketSize_show()` via `usb_endpoint_maxp()`
  - `type_show()` via `usb_endpoint_type()`
  - `interval_show()` via `usb_decode_interval()`
  - `direction_show()` via endpoint direction helpers
- Registration/removal: `usb_create_ep_devs()`, `usb_remove_ep_devs()`.
- Device type: `usb_ep_device_type` with `ep_device_release()`.

Dependencies:
- Device model/sysfs: `device_register()`, `device_unregister()`, attribute groups.
- USB descriptor helper APIs from `<linux/usb.h>`.

Integration role:
- Adds endpoint nodes beneath parent USB device/interface sysfs objects so tooling can inspect endpoint descriptors without parsing raw descriptors manually.
- Stores backpointer in `usb_host_endpoint->ep_dev`.

Risks:
- Endpoint sysfs state is tied to descriptor lifetime; `endpoint->ep_dev` must be cleared on removal.
- Only visible state is descriptor-derived; no dynamic transfer/runtime statistics here.
- Naming uses endpoint address (`ep_%02x`), so study needs to distinguish direction/type from separate attributes.

Study notes:
- This file is small but useful for understanding what usbcore exposes to userspace.
- Good reference for how endpoint descriptor fields are interpreted into readable units.
