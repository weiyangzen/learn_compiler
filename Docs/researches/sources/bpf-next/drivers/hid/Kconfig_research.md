# Research: sources/bpf-next/drivers/hid/Kconfig

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/Kconfig`
Top-level HID configuration tree. `HID_SUPPORT` gates the whole subsystem on `INPUT`; `HID` builds the core bus/layer; `HIDRAW`, `UHID`, `HID_GENERIC`, `HID_HAPTIC`, and a very large matrix of vendor/device drivers expose optional capability and per-device quirks. Integration is primarily via `depends on`, `select`, and subordinate `source` includes for `bpf`, `i2c-hid`, `intel-ish-hid`, `amd-sfh-hid`, `surface-hid`, `intel-thc-hid`, plus `usbhid` even when `HID` is off. Risk/study point: many options have hidden coupling through `select`; build/test behavior depends heavily on transport symbols like `USB_HID`, `BT_HIDP`, LED/power/input classes, and some symbols are compatibility shims (`HID_THINGM` selecting `HID_LED`).
