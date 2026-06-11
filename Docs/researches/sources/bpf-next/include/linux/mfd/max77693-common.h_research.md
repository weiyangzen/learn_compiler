# Research: sources/bpf-next/include/linux/mfd/max77693-common.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/max77693-common.h`
- Purpose: shared core device structure and type enum for MAX77693, MAX77705, and MAX77843 family drivers.
- Important symbols: `enum max77693_types` and `struct max77693_dev` holding per-subblock I2C clients, regmaps, regmap-IRQ chip handles, and primary IRQ.
- Dependencies: `i2c_client`, `regmap`, and regmap IRQ types via forward declarations/included headers elsewhere.
- Integration role: central MFD state spans PMIC, MUIC, haptic, charger, and LED blocks, with optional members depending on silicon variant.
- Risks/study notes: many fields are variant-specific (“Only MAX77693”, “Only MAX77843”, “Only MAX77705”), so users must gate access by `type`; the struct layout reveals the family has inconsistent slave-address partitioning across models.
