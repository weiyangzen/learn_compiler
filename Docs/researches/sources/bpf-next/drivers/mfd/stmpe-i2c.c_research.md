# Research: sources/bpf-next/drivers/mfd/stmpe-i2c.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stmpe-i2c.c`
**Purpose:** I2C transport shim for STMPE variants that delegates real logic to common `stmpe_probe()` / `stmpe_remove()`. **Key symbols:** SMBus byte/block transport functions, static `stmpe_client_info i2c_ci`, OF match table mapping compatible strings to part numbers. **Dependencies/integration:** shares the common core in `stmpe.c`; probe prefers OF part number when available, otherwise falls back to I2C ID. **Risks/study notes:** `i2c_ci` is static and mutated at probe time, which is common in older drivers but not ideal for concurrent multi-device state if callbacks ever relied on per-instance fields outside `stmpe`.
