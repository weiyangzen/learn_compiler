# Research: sources/bpf-next/sound/soc/codecs/cs35l41-spi.c

Source group: `group-004276-2d43074356e6`
Grouped report: `Docs/researches/groups/group-004276-2d43074356e6_research.md`

## `sources/bpf-next/sound/soc/codecs/cs35l41-spi.c`
- Purpose: SPI transport binding for CS35L40/41/51/53 variants, thin wrapper around common `cs35l41_probe()/remove()`.
- Important symbols/config:
  - `cs35l41_id_spi`, `cs35l41_of_match`, `cs35l41_acpi_match`: device discovery tables for SPI, OF, and ACPI.
  - `cs35l41_spi_probe()`: allocates `cs35l41_private`, caps SPI speed to `CS35L41_SPI_MAX_FREQ`, creates `devm_regmap_init_spi()` using exported `cs35l41_regmap_spi`, then delegates to common probe.
  - `cs35l41_spi_driver`: hooks PM via `cs35l41_pm_ops`.
- Dependencies: SPI core, ACPI/OF match infrastructure, local `cs35l41.h`, and exported regmap/PM/common-probe symbols from the shared/core CS35L41 code.
- Integration role: bus-specific front end; all codec logic, DSP bring-up, IRQ handling, and runtime PM live in the common/core files.
- Risks:
  - `dev_err_probe(cs35l41->dev, ...)` is called before `cs35l41->dev` is assigned; that relies on zeroed state and is likely a bug-prone ordering issue.
  - Only SPI max frequency is configured here; no extra transport quirks or validation.
- Study notes: minimal file. The key thing to inspect next is how `cs35l41_regmap_spi` differs from I2C (`pad_bits = 16`) and how `cs35l41_probe()` uses the initialized `regmap`.
