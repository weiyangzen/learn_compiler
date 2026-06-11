# Research: sources/bpf-next/drivers/mfd/mc13xxx-spi.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mc13xxx-spi.c`
- SPI front-end for MC13783/MC13892/MC34708: defines a custom `regmap_bus` because generic regmap-SPI is unsafe for this hardware/SoC combination, sets `SPI_CS_HIGH`, enforces single-transfer 24-bit register access, and passes the resulting regmap into `mc13xxx_common_init()`.
- The notable implementation detail is the errata-aware `mc13xxx_spi_read/write()` path, especially the double-write workaround for audio registers in `mc13xxx_spi_write()`. Risks/study notes: this transport is tightly coupled to device framing and host-controller behavior, so regmap settings like `reg_bits=7`, `pad_bits=1`, and `write_flag_mask=0x80` are ABI-relevant.
