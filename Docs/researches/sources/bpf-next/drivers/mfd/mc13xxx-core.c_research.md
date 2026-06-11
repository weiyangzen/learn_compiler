# Research: sources/bpf-next/drivers/mfd/mc13xxx-core.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mc13xxx-core.c`
- Shared Freescale MC13xxx core: provides locked regmap accessors, thin IRQ helpers on top of `regmap_irq`, revision decoding via `mc13xxx_variant`, ADC conversion orchestration in `mc13xxx_adc_do_conversion()`, DT flag parsing, and generic subdevice registration in `mc13xxx_common_init()`.
- Integration role is bus-agnostic PMIC core used by both I2C and SPI front-ends; child names are synthesized from the variant name (`"%s-regulator"`, `"%s-rtc"`, etc.) and passed the regmap IRQ domain. Risks/study notes: most `mc13xxx_add_subdevice*()` return values are ignored, ADC conversion uses a synchronous completion path with several unchecked register writes, and the design assumes 24-bit registers throughout.
