# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/pci-quicki2c.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/pci-quicki2c.c`
Purpose: PCI probe/remove/PM/IRQ orchestration for QuickI2C devices running HID-over-I2C on THC hardware. Important symbols: ACPI DSM/DSD readers, `quicki2c_get_acpi_resources()`, IRQ handlers, recovery path, DMA/report-buffer setup, `quicki2c_probe()`, and suspend/resume/freeze/restore/runtime PM methods.

Dependencies/integration: binds PCI THC devices to ACPI-described HIDI2C peripherals, configures THC I2C sub-IP and DMA, then hands protocol/HID work to `quicki2c-protocol.c` and `quicki2c-hid.c`. Risks/study notes: ACPI resource decoding and PM sequencing are the core complexity; runtime/hibernate paths explicitly save/restore sub-IP state because hardware lacks automatic register retention.
