# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-protocol.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-protocol.c`
Purpose: HIDSPI protocol implementation over THC, including command DMA writes, device descriptor/report descriptor retrieval, power commands, reset flow, async input report classification, and get/set report completion handling. Important symbols: `write_cmd_to_txdma()`, `quickspi_get_device_descriptor()`, `quickspi_get_report_descriptor()`, `quickspi_set_power()`, `quickspi_handle_input_data()`, `reset_tic()`, `quickspi_get_report()`, and `quickspi_set_report()`.

Dependencies/integration: consumes THC DMA/PIO helpers, ACPI `_RST`, HIDSPI wire structs/macros from kernel headers, and completion flags/waitqueues from `quickspi_device`. Risks/study notes: asynchronous state machine is the key topic; report/response types are decoded from DMA-fed buffers, timeouts gate almost every command, and report payload handling intentionally strips/adds report IDs depending on HIDSPI framing.
