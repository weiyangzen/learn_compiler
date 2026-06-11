# Research: sources/bpf-next/drivers/base/regmap/regmap-i2c.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-i2c.c`
- Purpose/integration: implements multiple I2C/SMBus regmap transports: raw I2C (`regmap_i2c`), SMBus byte/word/swapped-word, SMBus I2C block, 16-bit-register EEPROM-like block access, and a `BYTE_DATA`+`WORD_DATA` fallback for reg16 devices. `regmap_get_i2c_bus()` chooses a bus from adapter capabilities and `regmap_config`, then `__regmap_init_i2c()` / `__devm_regmap_init_i2c()` hand it to core regmap.
- Risks/study notes: behavior depends heavily on adapter functionality flags and adapter quirks, including per-transfer length caps that may clone and patch the bus descriptor with `free_on_exit`. The reg16 SMBus fallback only supports single-byte writes (`max_raw_write = 1`) and the “current address read” path assumes EEPROM-like auto-increment semantics.
