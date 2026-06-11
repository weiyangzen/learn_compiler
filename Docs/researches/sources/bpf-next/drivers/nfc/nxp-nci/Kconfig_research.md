# Research: sources/bpf-next/drivers/nfc/nxp-nci/Kconfig

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nxp-nci/Kconfig`
- Purpose: build-time configuration for the NXP NCI core and its I2C transport.
- Important symbols/config: `CONFIG_NFC_NXP_NCI` depends on `NFC_NCI`; `CONFIG_NFC_NXP_NCI_I2C` depends on the core plus `I2C`.
- Dependencies: kernel Kconfig infra and the generic NFC NCI stack.
- Integration role: controls whether `nxp_nci` and `nxp_nci_i2c` objects are built.
- Risks: none in code logic, but the help text makes clear this stack is kernel-NCI based and incompatible with NXP’s userspace `libnfc`.
- Study notes: there is no USB/UART stanza in this subset; only the generic core and I2C transport are present.
