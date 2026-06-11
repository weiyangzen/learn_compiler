# Research: sources/bpf-next/drivers/gpio/gpio-i8255.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-i8255.c`
- Purpose: shared library for Intel 8255 PPI devices, exposing one or more PPIs as a regmap-backed gpiochip.
- Important symbols/configuration: `I8255_NGPIO = 24`; `i8255_direction_mask()` handles port C nibble-granular direction bits; `i8255_ppi_init()` puts each PPI into mode-set output mode and zeros outputs; `i8255_reg_mask_xlate()` maps global GPIO offsets to regmap register/mask pairs.
- Dependencies/integration: exported helper `devm_i8255_regmap_register()` builds a `gpio_regmap_config`; expects caller-provided `regmap`, `parent`, optional names, and optional IRQ domain.
- Risks/study notes: helper assumes regmap caching and non-volatile control registers as documented in the header; initialization forces all ports to outputs low, which is a visible hardware side effect; multi-PPI addressing uses fixed 4-register strides.
