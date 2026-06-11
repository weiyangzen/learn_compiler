# Research: sources/bpf-next/drivers/i2c/busses/i2c-pasemi-pci.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pasemi-pci.c`
- Purpose: PCI frontend for the PA Semi SMBus core, mapping BAR0 I/O space, selecting default 100 kHz divider, and delegating nearly all behavior to `pasemi_i2c_common_probe()`.
- Key symbols/config: `pasemi_smb_pci_probe()`, PCI ID table `{ 0x1959, 0xa003 }`, and special-case `PASEMI_HW_REV_PCI` because old PCI variants lack a revision register.
- Dependencies/integration/risk: depends on PCI resource shape being I/O-space backed and on the shared core for registration and transfer logic. Low local complexity; most risk is inherited from the core plus assumptions about BAR type and fixed divider choice.
