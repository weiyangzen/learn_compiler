# Research: sources/bpf-next/drivers/i2c/busses/i2c-sis96x.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-sis96x.c`
- Purpose/integration: SiS96x SMBus PCI driver for one controller, using BAR-discovered I/O registers and exporting a standard SMBus adapter.
- Important symbols/config: `sis96x_transaction()` implements host-busy checking, “kill” recovery, fast host clock setup, sticky-status clearing, and timeout/error decoding; `sis96x_access()` supports QUICK/BYTE/BYTE_DATA/WORD_DATA/PROC_CALL and converts them to register writes plus `sis96x_transaction()`; probe validates PCI class and claims a fixed-size I/O window.
- Risks/study notes: the file explicitly notes incomplete vendor documentation and dependence on an external PCI quirk for discovery, so hardware assumptions are fragile; only one device is supported globally; there is no block-data support and all timing/error handling is hardcoded around simple polling.
