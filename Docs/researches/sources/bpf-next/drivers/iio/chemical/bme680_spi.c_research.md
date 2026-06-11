# Research: sources/bpf-next/drivers/iio/chemical/bme680_spi.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/bme680_spi.c`
SPI transport wrapper for BME680, notable because the device uses banked/page-selected register addressing in SPI mode. Key symbols are `struct bme680_spi_bus_context`, `bme680_regmap_spi_select_page()`, and custom `regmap_bus` callbacks that manage page switching and the SPI read/write bit. Integration role is adapting the common core to Bosch’s SPI quirk; main risk is page state correctness across warm boot and every register access.
