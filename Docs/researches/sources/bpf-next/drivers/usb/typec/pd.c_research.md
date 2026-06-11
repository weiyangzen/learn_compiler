# Research: sources/bpf-next/drivers/usb/typec/pd.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/pd.c`
- **Purpose:** Implements the USB Power Delivery sysfs object model: a top-level PD device, capability sets, and per-PDO child devices with typed attribute groups.
- **Key symbols/config:** `struct pdo` wraps a device plus `pdo` value and `object_position`. `add_pdo()` selects `device_type` and sysfs naming from PDO/APDO type tables; only PPS and SPR AVS APDOs are supported. `usb_power_delivery_register[_capabilities]()` allocate/register devices, while `*_unregister*()` tear them down.
- **Dependencies/integration:** Relies on helpers/macros from `<linux/usb/pd.h>` for decoding PDO fields, and on the device model/sysfs/class infrastructure. `pd_class` is the shared class for all `usb_power_delivery` instances.
- **Risks:** Unsupported APDO kinds are silently skipped after a warning, so sysfs is incomplete by design for newer capability types. Child PDO visibility logic hides many fixed-supply attributes for non-first PDOs; consumers must not assume every file appears on every PDO entry.
- **Study notes:** This file is mostly data-model plumbing: attribute groups encode spec fields into human-readable sysfs, and exported symbols are the kernel-facing API for other Type-C/PD drivers.
