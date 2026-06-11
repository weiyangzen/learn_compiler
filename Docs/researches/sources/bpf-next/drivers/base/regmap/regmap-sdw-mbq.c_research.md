# Research: sources/bpf-next/drivers/base/regmap/regmap-sdw-mbq.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-sdw-mbq.c`
- Purpose/integration: adds a SoundWire SDCA MBQ backend for 32-bit register addresses with multi-byte values written/read through `SDW_SDCA_MBQ_CTL()` sequencing. The context stores optional per-register sizing and deferrable-control policy (`struct regmap_sdw_mbq_cfg`), and `__regmap_init_sdw_mbq()` / devm init validate config then bind the fixed `regmap_sdw_mbq` bus.
- Risks/study notes: deferred transactions (`-ENODATA`) trigger one poll/retry cycle via `regmap_sdw_mbq_poll_busy()`, so timeout policy and `readable_reg` coverage affect whether busy status is polled or merely slept through. `mbq_size()` must never exceed the configured value width, and unsupported `val_bits`/`reg_bits`/`pad_bits` fail early.
