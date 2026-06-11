# Research: sources/bpf-next/drivers/nfc/nfcmrvl/Kconfig

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/Kconfig`
- Purpose: Kconfig for Marvell NFC drivers.
- Important symbols/config: `NFC_MRVL` core plus bus-specific `NFC_MRVL_USB`, `NFC_MRVL_UART`, `NFC_MRVL_I2C`, `NFC_MRVL_SPI`; USB/UART depend on NCI stack variants, I2C/SPI depend on the core.
- Integration/risk/study notes: this shows a classic layered design: a common Marvell core with multiple transports. Help text ties supported products/stack expectations to each bus flavor.
