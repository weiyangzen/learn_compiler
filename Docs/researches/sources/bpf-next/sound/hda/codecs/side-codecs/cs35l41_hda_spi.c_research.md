# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_spi.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_spi.c`
Purpose: thin SPI transport binding for the shared CS35L41 HDA driver.

Important symbols/configuration:
- `cs35l41_hda_spi_probe()` accepts only devices whose `dev_name()` contains `CSC3551`.
- Delegates common init to `cs35l41_hda_probe(..., spi_get_chipselect(spi, 0), spi->irq, devm_regmap_init_spi(...), SPI)`.
- `cs35l41_acpi_hda_match[]` only exposes `CSC3551`; PM hooks come from `cs35l41_hda_pm_ops`.

Dependencies/integration:
- Depends on SPI core, regmap SPI backend, and shared `cs35l41_hda.h`.
- Mirrors the I2C file but passes SPI chip-select as the per-device identifier.

Risks/study notes:
- Same `dev_name()` string-matching fragility as the I2C binding.
- Only one HID is supported on SPI in the visible code.
