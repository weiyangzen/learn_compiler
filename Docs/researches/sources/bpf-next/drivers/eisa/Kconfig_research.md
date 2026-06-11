# Research: sources/bpf-next/drivers/eisa/Kconfig

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/eisa/Kconfig`
- Purpose: Kconfig surface for the EISA subsystem and its bridge/root variants.
- Important config: `EISA` gates the subsystem; `EISA_VLB_PRIMING` enables x86-only VLB wake-up behavior for cards masquerading as EISA; `EISA_PCI_EISA` enables generic PCI-to-EISA bridge discovery; `EISA_VIRTUAL_ROOT` creates a synthetic root device on x86-only systems without PCI; `EISA_NAMES` builds the device-name database.
- Integration/study notes: the help text documents the intended topology split between real PCI/EISA bridges and the virtual fallback root. `EISA_NAMES` trades a larger image for better sysfs readability, and the comment explicitly warns `EISA_VIRTUAL_ROOT` is unsafe off x86.
