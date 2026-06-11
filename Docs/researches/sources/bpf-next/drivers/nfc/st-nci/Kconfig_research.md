# Research: sources/bpf-next/drivers/nfc/st-nci/Kconfig

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/Kconfig`
Purpose: Kconfig definitions for STMicroelectronics ST-NCI core and I2C/SPI transports.

Important symbols/configuration: `NFC_ST_NCI` core tristate, `NFC_ST_NCI_I2C` gated by `NFC_NCI && I2C`, `NFC_ST_NCI_SPI` gated by `NFC_NCI && SPI`.

Dependencies/integration: transport modules `select NFC_ST_NCI`, making the shared NCI/NDLC core available beneath both frontends.

Risks/study notes: no extra crypto or helper selects here; platform support hinges on generic NCI plus bus support.
