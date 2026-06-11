# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-hid.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-hid.c`
Purpose: HID low-level driver shim that exposes QuickI2C devices to the Linux HID core. Important symbols: `quicki2c_hid_ll_driver`, `quicki2c_hid_probe()/remove()`, parse callback using cached report descriptor, raw request routing to protocol helpers, and `quicki2c_hid_send_report()` for input delivery.

Dependencies/integration: depends on `quicki2c_device` populated by PCI/protocol setup and uses runtime PM around synchronous HID requests. Risks/study notes: thin wrapper by design; correctness mainly depends on protocol functions and whether descriptor/report buffers are valid before HID registration.
