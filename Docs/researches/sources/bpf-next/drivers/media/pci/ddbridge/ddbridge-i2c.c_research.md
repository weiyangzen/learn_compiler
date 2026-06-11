# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-i2c.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-i2c.c`
- Purpose: bridge-native I2C master implementation for `ddbridge`.
- Important symbols: `ddb_i2c_cmd()` submits hardware commands and waits on `completion`; `ddb_i2c_master_xfer()` handles 1-message write/read and 2-message write-then-read transactions; `ddb_i2c_add()` builds Linux `i2c_adapter` instances; `ddb_i2c_init()` maps all enabled buses from per-link `ddb_info`.
- Dependencies/integration: uses register layout from `ddb_regmap`, interrupt completion via `ddb_irq_set()`, and low-level MMIO helpers from `ddbridge-io.h`. Port probing and tuner attach in `ddbridge-core.c` depend on these adapters.
- Error handling: timeout path dumps global and per-link interrupt state plus I2C monitor registers, then returns `-EIO`.
- Risks/study notes: transfer support is intentionally narrow; unsupported message patterns fall back to `-EIO`. Completion is interrupt-driven, so misconfigured IRQ routing will look like I2C timeout rather than a clearer bus-init failure.
