# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-dev.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-dev.h`
Purpose: QuickSPI device IDs, ACPI function numbers, packet sizing constants, device state enum, driver-data struct, and `struct quickspi_device`. Important configuration: platform max packet sizes, performance limitation field masks, autosuspend default, and waitqueues/flags for reset, non-DMA interrupts, report-descriptor completion, and get/set report completion.

Dependencies/integration: shared state between the QuickSPI PCI driver, transport protocol, and HID shim. Risks/study notes: this header exposes a more asynchronous protocol model than QuickI2C, with several explicit completion waitqueues that later drive timeout behavior in `quickspi-protocol.c`.
