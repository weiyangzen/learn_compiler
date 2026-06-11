# Research: sources/bpf-next/drivers/usb/roles/class.c

Source group: `group-003450-a7de1009c709`
Grouped report: `Docs/researches/groups/group-003450-a7de1009c709_research.md`

## `sources/bpf-next/drivers/usb/roles/class.c`
- Purpose: implements the USB role-switch class device, registration API, sysfs exposure, firmware-node discovery, and module reference management.
- Important symbols: `struct usb_role_switch` stores callbacks (`set`, optional `get`), cached `role`, related devices, userspace-control flag, and an embedded `struct device`; exported APIs include `usb_role_switch_register()`, `usb_role_switch_unregister()`, `usb_role_switch_get()/put()`, `fwnode_usb_role_switch_get()`, `usb_role_switch_set_role()`, `usb_role_switch_get_role()`, and drvdata helpers.
- Dependencies: Linux device model, component framework, firmware-node/device-connection lookup, sysfs, uevents, module refcounting, and `linux/usb/role.h`.
- Integration role: central rendezvous point between role-switch providers and consumers; providers register a switch device, consumers locate it via parent/connection/fwnode and drive role changes through the exported API.
- Risks: `usb_role_switch_set_role()` returns `0` for `ERR_OR_NULL(sw)`, which suppresses misuse/failure; sysfs `role_store()` accepts boolean false as a synonym for `USB_ROLE_NONE`; cached-vs-hardware role behavior depends on whether provider supplies `.get`.
- Study notes: if the switch device has an fwnode, `component_add()` links it to a connector via `connector_ops`, creating reciprocal sysfs symlinks; userspace write access to `role` is entirely gated by `allow_userspace_control`.
