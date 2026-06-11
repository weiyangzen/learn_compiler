# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_i2c.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_i2c.h`
- **Purpose/integration:** Declares I2C init/exit and a couple of local flag macros (`I2C_STOP`, `I2C_READ`).
- **Risks/study notes:** The flag macros are not central in the visible implementation; most control bits come from `mantis_reg.h`.
