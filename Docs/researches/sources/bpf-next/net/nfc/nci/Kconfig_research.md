# Research: sources/bpf-next/net/nfc/nci/Kconfig

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/nci/Kconfig`
- Purpose: build-time configuration for the NCI subsystem and optional SPI/UART transports.
- Important symbols: `CONFIG_NFC_NCI`, `CONFIG_NFC_NCI_SPI`, `CONFIG_NFC_NCI_UART`; SPI selects `CRC_CCITT`.
- Dependencies: top-level `NFC` plus `SPI` or `TTY` for transport-specific modules.
- Integration role: gates compilation of the NCI core and link-layer transport objects.
- Risks: none in logic; configuration shape indicates transport layering is modular, with core usable independently from SPI/UART helpers.
- Study notes: this explains why `Makefile` splits `nci.o` from `nci_spi.o` and `nci_uart.o`.
