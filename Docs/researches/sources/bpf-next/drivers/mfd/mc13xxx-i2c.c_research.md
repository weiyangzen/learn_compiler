# Research: sources/bpf-next/drivers/mfd/mc13xxx-i2c.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mc13xxx-i2c.c`
- I2C front-end for MC13892/MC34708: selects the chip variant through ID/OF match data, creates a 24-bit regmap (`reg_bits=8`, `val_bits=24`), stores the parent IRQ, and delegates all higher-level setup to `mc13xxx_common_init()`.
- This file is intentionally thin; the important configuration is the regmap format and the variant binding tables. Study note: only MC13892 and MC34708 are matched here, while MC13783 support is SPI-only in this subset.
