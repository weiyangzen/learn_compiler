# Research: sources/bpf-next/drivers/gpio/gpio-altera-a10sr.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-altera-a10sr.c`
- Purpose: platform GPIO child for the Altera Arria10 MAX5 System Resource chip, exposing 12 PMIC-style GPIOs through a parent regmap.
- Important symbols/config: static template `altr_a10sr_gc` provides get/set/direction ops; valid input/output ranges are enforced relative to `ALTR_A10SR_LED_VALID_SHIFT`, with reads coming from `ALTR_A10SR_PBDSW_REG` and outputs written into `ALTR_A10SR_LED_REG`.
- Dependencies/integration/risk/study notes: depends on the parent `struct altr_a10sr` MFD for the regmap and on DT compatible `"altr,a10sr-gpio"`; the line numbering is offset by LED-valid shift constants, so register-to-GPIO mapping is not direct and is worth checking against parent header definitions.
