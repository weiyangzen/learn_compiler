# Research: sources/bpf-next/drivers/mfd/simple-mfd-i2c.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/simple-mfd-i2c.c`
**Purpose:** generic “simple MFD over I2C” parent that creates one shared regmap and then either populates DT children or static `mfd_cell`s. **Key symbols:** `simple_mfd_i2c_probe()`, default `regmap_config_8r_8v`, per-device `simple_mfd_data` instances for Silergy/Maxim/Spacemit, OF match table. **Dependencies/integration:** ties together `devm_regmap_init_i2c()`, `devm_mfd_add_devices()`, and `devm_of_platform_populate()`; children are expected to fetch the parent regmap via `dev.parent`. **Risks/study notes:** intentionally minimal, so behavior is entirely driven by match data and DT shape; if no `simple_mfd_data` exists, it silently falls back to 8-bit reg/val and DT-only children.
