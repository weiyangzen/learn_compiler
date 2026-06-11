# Research: sources/bpf-next/drivers/base/regmap/regmap-w1.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-w1.c`
- Purpose/integration: 1-Wire regmap backend with three fixed address/value layouts: `a8/v8`, `a8/v16`, and `a16/v16`, all implemented with `w1_reset_select_slave()`, per-byte bus I/O, and manual little-endian assembly/disassembly. `regmap_get_w1_bus()` selects a static bus from `config->reg_bits`/`val_bits`, then init wrappers delegate to core regmap.
- Risks/study notes: every access serializes on `sl->master->bus_mutex`, returns `-ENODEV` if slave selection fails, and bounds-checks register numbers before bus traffic. There is no generic raw/bulk path here, so only the three exact layouts are usable.
