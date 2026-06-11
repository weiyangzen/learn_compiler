# Research: sources/bpf-next/drivers/mfd/simple-mfd-i2c.h

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/simple-mfd-i2c.h`
**Purpose:** small shared descriptor for the generic simple-I2C MFD driver. **Key symbols:** `struct simple_mfd_data` with optional `regmap_config`, `mfd_cell`, and `mfd_cell_size`. **Dependencies/integration:** consumed by `simple-mfd-i2c.c` OF match data. **Risks/study notes:** no validation helpers here; correctness depends on C-side match entries providing consistent cell pointer/count pairs.
