# Research: sources/bpf-next/drivers/mtd/maps/scb2_flash.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/scb2_flash.c`
- Purpose: PCI-attached BIOS flash driver for Intel SCB2 boards via the ServerWorks CSB5 southbridge.
- Key symbols/config: `scb2_flash_probe()` enables flash decode via PCI config register `CSB5_FCR`; `scb2_fixup_mtd()` rewrites size/erase geometry because the board wires a 16-bit chip through an 8-bit-visible, high-address-biased window; it requires `CFI_INTERFACE_X16_ASYNC`.
- Dependencies/integration/risk: depends on PCI config space, `request_mem_region()`/`ioremap()`, CFI structures (`struct cfi_private`), and generic MTD map probing. Risks are hardware-specific geometry surgery, continuing after ROM window reservation failure, and a suspicious cleanup path that calls `mtd_device_unregister()` on probe-fixup failure before the device was ever registered.
