# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda_spi.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda_spi.c`
Purpose: SPI binding for CS35L54/56/57 HDA devices.

Important symbols/configuration:
- `cs35l56_hda_spi_probe()` allocates `struct cs35l56_hda`, runs `cs35l56_init_config_for_spi()`, optionally enables hibernation, creates SPI regmap, then calls `cs35l56_hda_common_probe(..., spi_get_chipselect(spi, 0))`.
- Post-probe IRQ setup mirrors the I2C binding.
- ID tables and ACPI match support `CSC3554/3556/3557`.

Dependencies/integration:
- Depends on SPI config helper `cs35l56_init_config_for_spi()` plus the shared common probe/remove logic.

Risks/study notes:
- Common probe uses chip-select as per-device `id`; correctness depends on ACPI `cirrus,dev-index` matching that numbering.
- Same unwind pattern as I2C if IRQ setup fails.
