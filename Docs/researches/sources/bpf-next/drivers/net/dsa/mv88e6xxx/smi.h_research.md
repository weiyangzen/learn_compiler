# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/smi.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/smi.h`
- **Purpose:** SMI command/data register definitions plus inline wrappers for active bus ops.
- **Key symbols:** `MV88E6XXX_SMI_CMD_*` mode/op/address masks, `mv88e6xxx_smi_init()`, and wrappers `mv88e6xxx_smi_read/write()`.
- **Dependencies/integration:** Depends on `chip->smi_ops` being populated by `smi.c`.
- **Risks:** The wrappers return `-EOPNOTSUPP` if ops are absent; callers must have initialized SMI first.
- **Study notes:** Minimal header; most value is in understanding the indirect command encoding consumed by `smi.c`.
