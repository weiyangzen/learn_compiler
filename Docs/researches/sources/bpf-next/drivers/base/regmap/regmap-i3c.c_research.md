# Research: sources/bpf-next/drivers/base/regmap/regmap-i3c.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-i3c.c`
- Purpose/integration: a minimal I3C regmap backend using SDR transfers via `i3c_device_do_xfers()`, with single-message write and two-message write-then-read helpers (`regmap_i3c_write()`, `regmap_i3c_read()`). `__regmap_init_i3c()` and `__devm_regmap_init_i3c()` bind this fixed bus to `&i3c->dev`.
- Risks/study notes: there is no bus-selection logic or config validation here, so correctness depends on the caller’s `regmap_config` matching what the device expects. The implementation is intentionally thin and delegates framing and locking to the I3C core.
