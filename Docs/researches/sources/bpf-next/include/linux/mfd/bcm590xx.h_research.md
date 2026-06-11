# Research: sources/bpf-next/include/linux/mfd/bcm590xx.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/bcm590xx.h`
- Purpose: common identity and shared-state header for Broadcom BCM59054/BCM59056 PMUs with dual I2C/regmap instances.
- Important symbols: PMU ID constants double as device types, revision constants for digital/analog subrevisions, `enum bcm590xx_regmap_type`, max-register constants for primary/secondary maps, and `struct bcm590xx`.
- Dependencies/integration: depends on `device`, `i2c`, and `regmap`; the split `i2c_pri`/`i2c_sec` and `regmap_pri`/`regmap_sec` show that child devices must address two register spaces through a shared core object.
- Risks: chip revision is split into digital and analog values, so compatibility checks must consider both. Dual-regmap devices are easy to misuse if a child targets the wrong bus/map.
- Study notes: the important architectural clue is that “primary” and “secondary” are first-class addressing domains, not just implementation detail.
