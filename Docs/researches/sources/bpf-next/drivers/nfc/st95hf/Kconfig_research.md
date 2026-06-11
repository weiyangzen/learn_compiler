# Research: sources/bpf-next/drivers/nfc/st95hf/Kconfig

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st95hf/Kconfig`
Purpose: Kconfig for the ST95HF SPI-based NFC digital transceiver driver.

Important symbols/configuration: single option `NFC_ST95HF`, depending on `SPI && NFC_DIGITAL`.

Dependencies/integration: indicates this driver uses the `nfc_digital` stack rather than HCI/NCI.

Risks/study notes: selects no helper libraries here; all implementation detail is in `spi.o` and `core.o`, which are not shown.
