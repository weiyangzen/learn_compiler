# Research: sources/bpf-next/drivers/memstick/host/rtsx_usb_ms.c

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/memstick/host/rtsx_usb_ms.c`
- Purpose: platform-side Realtek USB MemoryStick host driver layered on the `rtsx_usb` core; sends controller register scripts plus bulk transfers instead of MMIO.
- Key symbols/deps/integration: `struct rtsx_usb_ms`, pull-control and power sequencing helpers, byte-vs-bulk transfer routines (`ms_write_bytes`, `ms_read_bytes`, `ms_transfer_data`), workqueue-based request execution, card polling, and system/runtime PM callbacks; integrates as a `memstick_host` backed by `rtsx_ucr`.
- Risks/study notes: card change detection is partly polling-based after power-on; error recovery depends on controller-specific register clears (`ms_clear_error`); transport mode varies by card type and interface mode, so this file is the main place to study USB-specific deviations from PCI hosts.
