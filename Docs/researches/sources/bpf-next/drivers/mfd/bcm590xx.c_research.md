# Research: sources/bpf-next/drivers/mfd/bcm590xx.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/bcm590xx.c`
- Purpose: I2C MFD core for Broadcom BCM59054/BCM59056 PMUs with separate primary and secondary I2C address spaces.
- Important symbols: primary/secondary regmap configs, `bcm590xx_parse_version()`, child cell `bcm590xx-vregs`, PMU ID/revision register constants.
- Dependencies/config: OF match data supplies expected PMU ID; secondary I2C client is created at primary address with bit 2 set.
- Integration role: probe creates regmaps for both address spaces, validates PMU ID against compatible, reads analog/digital revision fields, then registers voltage-regulator children.
- Risks: manual `i2c_new_dummy_device()` lifecycle requires explicit unregister on failure; no IRQ or additional child functions visible here.
- Study notes: the interesting design point is the dual-address PMU model represented as two shared regmaps inside one core object.
