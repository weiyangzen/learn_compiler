# Research: sources/bpf-next/sound/soc/codecs/cs35l56-spi.c

Source group: `group-004277-a20d43f73811`
Grouped report: `Docs/researches/groups/group-004277-a20d43f73811_research.md`

## `sources/bpf-next/sound/soc/codecs/cs35l56-spi.c`
- Purpose: SPI transport binding for the CS35L56 ASoC codec driver.
- Important symbols/config: `cs35l56_spi_probe()` allocates `struct cs35l56_private`, seeds `base.type = 0x56`, creates the SPI regmap via `cs35l56_regmap_spi`, marks `can_hibernate = true`, then runs `cs35l56_init_config_for_spi()`, `cs35l56_common_probe()`, `cs35l56_init()`, and optional IRQ registration.
- Dependencies: SPI core, shared regmap config from `cs35l56-shared.c`, and common/core probe/remove logic from `cs35l56.c`; PM hooks reuse `cs35l56_pm_ops_i2c_spi`.
- Integration role: thin bus wrapper that binds ACPI/`spi_device_id` matching to the generic codec core. It does not own audio/DSP logic.
- Risks: `base.type` is preset before hardware discovery, so probe depends on later `cs35l56_hw_init()` correcting/confirming identity; if `cs35l56_init()` succeeds but IRQ request fails, cleanup relies on `cs35l56_remove()`.
- Study notes: this file is intentionally small because the transport-specific complexity for SPI reset semantics lives in `cs35l56-shared.c`.
