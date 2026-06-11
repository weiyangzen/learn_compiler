# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-protocol.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-protocol.h`
Purpose: small public protocol API for QuickI2C operations. Important symbols: power/report/reset/device-descriptor/report-descriptor function declarations.

Dependencies/integration: imported by the PCI driver and HID shim to keep transport logic in `quicki2c-protocol.c`. Risks/study notes: interface is intentionally narrow; semantic details like buffer ownership and returned lengths are defined only by the implementation.
