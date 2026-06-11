# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/smi.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/smi.c`
- **Purpose:** Selects and implements the switch management transport: direct MDIO addressing, dual-direct addressing, or indirect command/data windowing.
- **Key symbols:** `mv88e6xxx_smi_direct_*`, `mv88e6xxx_smi_indirect_*`, and `mv88e6xxx_smi_init()` which chooses `chip->smi_ops` based on `dual_chip`, `multi_chip`, and `sw_addr`.
- **Dependencies/integration:** Uses nested mdiobus accessors and the SMI command/data register format from `smi.h`; higher-level register read/write paths depend on `chip->smi_ops`.
- **Risks:** Addressing mode is strap/config dependent; choosing the wrong ops table breaks all register access. Indirect mode assumes command busy state is clear on entry and exit.
- **Study notes:** This is the transport abstraction boundary below `mv88e6xxx_read/write`; direct and indirect paths are intentionally parallel.
