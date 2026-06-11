# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-dev.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-dev.h`
Purpose: QuickI2C device IDs, ACPI/property constants, device state enums, ACPI parameter structs, platform capability data, and `struct quicki2c_device`. Important configuration: per-platform max detect sizes/delay limits, autosuspend defaults, supported I2C speed thresholds, and fields for HID descriptor/report buffers and reset waitqueue state.

Dependencies/integration: shared data model for QuickI2C PCI, protocol, and HID layers. Risks/study notes: multiple firmware/platform-derived parameters are cached here and later trusted by DMA/protocol code; the header defines the effective contract for how ACPI data drives THC timing configuration.
