# Research: sources/bpf-next/drivers/nfc/s3fwrn5/Makefile

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/Makefile`
Purpose: Builds Samsung S3FWRN5 core and its I2C/UART transport modules.

Important symbols/configuration: core object aggregation `s3fwrn5-objs = core.o firmware.o nci.o phy_common.o`; transport modules are thin wrappers (`i2c.o`, `uart.o`).

Dependencies/integration: `CONFIG_NFC_S3FWRN5` yields shared core object; transport configs build separate modules that link against that shared code.

Risks/study notes: clean separation makes transport-specific debugging easier; changes in shared headers affect all three modules.
