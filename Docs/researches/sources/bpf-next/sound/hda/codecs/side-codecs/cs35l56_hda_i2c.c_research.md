# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda_i2c.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda_i2c.c`
Purpose: I2C binding for CS35L54/56/57 HDA devices.

Important symbols/configuration:
- `cs35l56_hda_i2c_probe()` allocates `struct cs35l56_hda`, initializes `base.dev`, optional hibernation support, creates I2C regmap, calls `cs35l56_hda_common_probe()`, then requests IRQ with `cs35l56_irq_request()`.
- Device IDs carry `driver_data` values `0x3554`, `0x3556`, `0x3557`, which the common probe uses as the HID/type.
- ACPI match table exposes `CSC3554/3556/3557`; PM delegates to `cs35l56_hda_pm_ops`.

Dependencies/integration:
- Thin wrapper over the common file plus shared IRQ setup in the CS35L56 library.

Risks/study notes:
- If IRQ request fails after common probe succeeds, the file manually calls `cs35l56_hda_remove()` to unwind.
- No extra platform logic here; all quirks live in the common implementation.
