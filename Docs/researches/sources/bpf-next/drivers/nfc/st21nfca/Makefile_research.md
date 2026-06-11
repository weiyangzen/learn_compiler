# Research: sources/bpf-next/drivers/nfc/st21nfca/Makefile

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st21nfca/Makefile`
Purpose: Builds the ST21NFCA HCI core and its I2C transport module.

Important symbols/configuration: core object set `core.o dep.o se.o vendor_cmds.o`; transport module `st21nfca_i2c.o`.

Dependencies/integration: separates PHY framing from HCI/DEP/SE logic.

Risks/study notes: no additional transport variants here; all advanced behavior lives in the core objects.
