# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_i2c.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_i2c.h`
- **Purpose/integration:** Defines the generic `mgb4_i2c_client` wrapper, `mgb4_i2c_kv` config-table entries, and the public read/write/mask/configure helpers.
- **Risks/study notes:** This header is the shared abstraction boundary used by VIN, VOUT, core module detection, and sysfs reconfiguration code.
