# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_i2c.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda_i2c.c`
Purpose: thin I2C transport binding for the shared CS35L41 HDA side-codec driver.

Important symbols/configuration:
- `cs35l41_hda_i2c_probe()` identifies supported ACPI/HID variants by substring-matching `dev_name()` against `CLSA0100`, `CLSA0101`, `CSC3551`.
- Successful probe delegates to `cs35l41_hda_probe(..., devm_regmap_init_i2c(...), I2C)`.
- `cs35l41_hda_i2c_remove()` delegates teardown to `cs35l41_hda_remove()`.
- `cs35l41_acpi_hda_match[]` and `cs35l41_hda_i2c_id[]` define discovery; PM is inherited from `cs35l41_hda_pm_ops`.

Dependencies/integration:
- Depends on shared definitions in `cs35l41_hda.h`, Linux I2C core, regmap, ACPI matching.
- Integration role is bus-specific adapter only; all policy and hardware init live in the common layer.

Risks/study notes:
- Device recognition relies on `dev_name()` string content rather than only ID tables; that is deliberate for serial-multi-instantiate cases but is brittle if naming conventions change.
- Probe returns `-ENODEV` for any unrecognized name even if ACPI matched the driver.
