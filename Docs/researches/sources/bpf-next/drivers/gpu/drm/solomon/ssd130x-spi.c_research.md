# Research: sources/bpf-next/drivers/gpu/drm/solomon/ssd130x-spi.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/solomon/ssd130x-spi.c`
Purpose: SPI transport glue for the SSD130X core. Key pieces are `ssd130x_spi_transport`, the custom regmap write callback that flips `dc` based on `SSD13XX_COMMAND` vs `SSD13XX_DATA`, and SPI/OF/variant matching; dependencies are SPI, GPIO, regmap, and the shared core API. Risks/study notes: the transport assumes the core always prefixes control bytes correctly and offers no real read path beyond `-EOPNOTSUPP`.
