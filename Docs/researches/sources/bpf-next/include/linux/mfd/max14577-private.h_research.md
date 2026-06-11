# Research: sources/bpf-next/include/linux/mfd/max14577-private.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/max14577-private.h`
- Purpose: internal register/IRQ/limit definitions and convenience regmap helpers for MAX14577/MAX77836 MFD support.
- Important symbols: I2C slave addresses, `enum maxim_device_type`, register enums for MUIC/charger/PMIC/fuel gauge, charger-type enum with MAX77836-specific remapped values, many register-field macros, current/voltage limit constants, `enum max14577_irq`, `struct max14577`, and inline regmap wrappers.
- Dependencies: `i2c.h`, `regmap.h`, and regmap IRQ framework via forward-declared `struct regmap_irq_chip_data`.
- Integration role: gives internal drivers a unified view of shared blocks while hiding raw register access behind thin wrappers; the combined charger-type enum is explicitly used to normalize two related chips with incompatible encoded values.
- Risks/study notes: mixed-chip support is the main footgun: some bit positions/macros have different meanings on MAX14577 vs MAX77836; helper `max14577_read_reg()` writes `*dest` even if `regmap_read()` fails, so callers should rely on return code first; constants encode hardware limits used for regulator/charger value translation.
