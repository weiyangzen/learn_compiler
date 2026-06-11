# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_reg.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_reg.h`
- **Purpose/integration:** Register/bitfield ABI for the Mantis bridge: interrupt bits, DMA control, I2C control, GPIF/HIF/PCMCIA registers, and UART registers shared across the whole driver.
- **Risks/study notes:** This is the authoritative map for interpreting every `mmread/mmwrite` in the Mantis subtree. Some symbols are duplicated in different register contexts (`MANTIS_GPIF_PCMCIAREG`, `MANTIS_GPIF_PCMCIAIOM`), so callers must use the right register namespace.
