# Research: sources/bpf-next/drivers/iio/dac/rohm-bd79703.c

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/rohm-bd79703.c`
- Purpose: SPI regmap driver for ROHM BD79700/701/702/703 multi-channel DAC variants with differing channel counts and supply/reference wiring.
- Important symbols/config: address-as-mode trick described in comments, per-variant channel tables including non-linear addressing for BD79702, scale-only read support and direct raw write support.
- Dependencies/integration/risk: depends on SPI regmap and regulators (`vcc`, plus `vfs` on parts that have it). Study note: the driver initializes all outputs to zero using `BD79703_REG_OUT_ALL`, but has no raw readback shadow, so only scale is readable.
