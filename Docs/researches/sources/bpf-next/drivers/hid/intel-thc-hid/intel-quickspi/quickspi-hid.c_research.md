# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-hid.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-hid.c`
Purpose: HID low-level glue for QuickSPI devices. Important symbols: `quickspi_hid_ll_driver`, descriptor parse callback, runtime-PM-wrapped raw requests, `quickspi_hid_probe()/remove()`, and `quickspi_hid_send_report()`.

Dependencies/integration: registers the enumerated HIDSPI device with the HID core after PCI/protocol setup has fetched descriptors and allocated buffers. Risks/study notes: similarly thin to QuickI2C; request handling assumes protocol code manages synchronous completion and correct report framing.
