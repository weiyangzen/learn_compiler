# Research: sources/bpf-next/drivers/nfc/st-nci/Makefile

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/Makefile`
Purpose: Builds the ST-NCI shared core and separate I2C/SPI transport modules.

Important symbols/configuration: core module aggregates `ndlc.o core.o se.o vendor_cmds.o`; bus modules are `st-nci_i2c.o` and `st-nci_spi.o`.

Dependencies/integration: transport objects are thin wrappers around the shared NDLC + NCI core.

Risks/study notes: secure-element and vendor-command logic are always part of the core build, not optional subfeatures.
