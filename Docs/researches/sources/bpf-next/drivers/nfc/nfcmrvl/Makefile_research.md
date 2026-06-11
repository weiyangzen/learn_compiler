# Research: sources/bpf-next/drivers/nfc/nfcmrvl/Makefile

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/Makefile`
- Purpose: build rules for Marvell NFC drivers.
- Important symbols/config: `nfcmrvl-y += main.o fw_dnld.o` builds the core composite; `nfcmrvl_usb.o`, `nfcmrvl_uart.o`, `nfcmrvl_i2c.o`, and `nfcmrvl_spi.o` are transport composites.
- Integration/risk/study notes: even without the source bodies, this file shows firmware download is part of the common core, while bus-specific implementations are separate loadable modules gated by their own configs.
