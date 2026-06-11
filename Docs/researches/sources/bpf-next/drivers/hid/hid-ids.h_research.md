# Research: sources/bpf-next/drivers/hid/hid-ids.h

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-ids.h`
Purpose: central vendor/device ID registry for HID drivers in this subtree.

- Important symbols/config: thousands of `USB_VENDOR_ID_*`, `USB_DEVICE_ID_*`, plus some `I2C_*` and bus-specific constants; include guard `HID_IDS_H_FILE`.
- Dependencies: consumed by nearly every HID driver for `HID_USB_DEVICE`, `HID_BLUETOOTH_DEVICE`, etc.
- Integration role: provides compile-time identity constants so per-device drivers stay readable and consistent.
- Risks: header is purely declarative, but duplication/inconsistency is possible in a file of this size; changes here can affect many unrelated drivers.
- Study notes: for this work item, relevant IDs include FT260, GreenAsia, Gembird, Glorious, Google, Goodix, MSI, Gyration, Holtek, Huawei, and iCade entries referenced by the corresponding drivers above.
