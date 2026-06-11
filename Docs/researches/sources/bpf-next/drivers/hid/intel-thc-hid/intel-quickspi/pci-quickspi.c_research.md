# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/pci-quickspi.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/pci-quickspi.c`
Purpose: PCI/ACPI/IRQ/PM glue for QuickSPI HID-over-SPI devices over THC. Important symbols: per-platform `quickspi_driver_data`, ACPI DSM parsing in `quickspi_get_acpi_resources()`, reset/recovery logic, DMA setup, probe/remove/shutdown, and full system/runtime PM callbacks.

Dependencies/integration: configures THC SPI read/write engines from ACPI-provided opcodes/IO modes/frequency/LTR values, then delegates protocol/HID behavior to `quickspi-protocol.c` and `quickspi-hid.c`. Risks/study notes: this file carries more protocol-adjacent setup than QuickI2C because SPI transport parameters come from ACPI; watch state transitions around reset, interrupt trigger mode, and PM restore paths.
