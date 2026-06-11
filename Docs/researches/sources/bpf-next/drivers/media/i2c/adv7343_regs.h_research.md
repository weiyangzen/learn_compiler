# Research: sources/bpf-next/drivers/media/i2c/adv7343_regs.h

Source group: `group-002129-fccdfc6b5355`
Grouped report: `Docs/researches/groups/group-002129-fccdfc6b5355_research.md`

## `sources/bpf-next/drivers/media/i2c/adv7343_regs.h`
- Purpose: register map, standard-info struct, defaults, bit masks, and control ranges for the ADV7343 encoder.
- Important symbols/configuration: `struct adv7343_std_info` defines the standard/FSC translation table shape used in the C driver; macros group hardware programming by register families (`POWER_MODE`, `MODE_SELECT`, `SD_MODE_REG*`, `HD_MODE_REG*`, FSC registers) and by bit semantics such as `SD_STD_MASK`, `YUV_OUTPUT_SELECT`, DAC enables, and control ranges.
- Dependencies/integration: this header is the local hardware contract for `adv7343.c`; it also exposes compile-time constants used to seed cached register shadows.
- Risks/study notes: SD/HD mode bit masks are compact and reused in read-modify-write flows, so bad shadow-state handling in the driver would directly corrupt these fields; the duplicate semantic layers of “default register values” and “software shadow initial values” are worth comparing when studying init behavior.
