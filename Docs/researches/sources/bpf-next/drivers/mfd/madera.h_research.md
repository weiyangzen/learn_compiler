# Research: sources/bpf-next/drivers/mfd/madera.h

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/madera.h`
Purpose: Internal header for Madera MFD code, declaring shared core entry points, PM/OF metadata, variant regmap configs, and patch hooks.

Important symbols/configuration:
- Declares `madera_dev_init`, `madera_dev_exit`, `madera_name_from_type`.
- Exposes `madera_pm_ops` and `madera_of_match` for bus frontends.
- Declares per-variant 16-bit and 32-bit regmap configs for SPI and I2C, plus patch functions.

Dependencies/integration:
- Includes `<linux/of.h>` and `<linux/pm.h>`.
- Assumes `struct madera` and `enum madera_type` come from external headers included by C files.

Risks:
- This header is a central contract between the core and bus frontends; any mismatch in declared regmap configs or patch functions breaks build/link.
- No include for regmap types here, so indirect inclusion from users must provide them.

Study notes:
- Useful map of what variant-specific objects the rest of the MFD implementation expects to exist.
