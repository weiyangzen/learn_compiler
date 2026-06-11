# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_property.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_property.c`
Purpose: platform-property override layer for CS35L41 HDA systems whose ACPI `_DSD` is missing, incomplete, or wrong.

Important symbols/configuration:
- `struct cs35l41_config` models per-subsystem overrides: amp count, boost type, channel map, GPIO indexes, and internal-boost electrical values.
- `cs35l41_config_table[]` is the core static quirk database keyed by subsystem ID strings; it overrides boost topology, GPIO layout, and speaker ordering for many OEM SKUs.
- `cs35l41_add_gpios()` synthesizes ACPI GPIO mappings (`reset-gpios`, `spk-id-gpios`, `cs-gpios`) via `devm_acpi_dev_add_driver_gpios()`.
- `generic_dsd_config()` is the main override path. It:
  - finds the matching quirk by `acpi_subsystem_id`,
  - optionally injects GPIO mappings when `_DSD` is absent,
  - derives per-amp `index` from SPI chip-select or I2C address,
  - fetches reset GPIO and speaker ID,
  - populates `cs35l41->hw_cfg` including boost type and GPIO functions.
- Special handlers:
  - `hp_i2c_int_2amp_dual_spkid()` handles HP dual-speaker-id systems without `_DSD`.
  - `lenovo_legion_no_acpi()` handles CLSA0100/0101 systems with no usable ACPI properties.
  - `missing_speaker_id_gpio2()` patches in a missing speaker-ID GPIO before calling `cs35l41_hda_parse_acpi()`.
- `cs35l41_prop_model_table[]` maps `(HID, SSID)` to one of those handlers.
- `cs35l41_add_dsd_properties()` is the exported dispatcher.

Dependencies/integration:
- Depends on `cs35l41_hda_property.h`, `cs35l41_hda.h`, ACPI GPIO mapping APIs, GPIO descriptor APIs, SPI APIs, and helper callbacks like `cs35l41_get_speaker_id()` and `cs35l41_hda_parse_acpi()`.
- Sits between low-level bus probe and shared hardware config parsing, effectively normalizing broken firmware descriptions into a usable `hw_cfg`.

Risks/study notes:
- Large static quirk tables are maintenance-heavy and easy to drift from real platform wiring.
- The `index` derivation rules differ between SPI, 2-amp I2C, and 3/4-amp I2C; that logic is central to correct left/right mapping.
- GPIO injection is intentionally skipped or partially skipped when `_DSD` already exists, so some broken-but-present ACPI descriptions can only be partially corrected.
- SPI CS handling is fragile: it only supports manual CS override for exactly 2 amps and depends on toggling one GPIO high to avoid bus contention.
