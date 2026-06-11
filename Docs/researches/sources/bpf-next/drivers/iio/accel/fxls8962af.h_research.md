# Research: sources/bpf-next/drivers/iio/accel/fxls8962af.h

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/fxls8962af.h`
Shared header for the FXLS8962AF family. It defines simple chip enum indices, declares the core probe entry point, and exports PM ops plus separate I2C and SPI regmap configs. Integration role: keeps transport wrappers trivial and transport-agnostic beyond regmap construction. Study note: chip selection by frontend IDs is not passed into core probe; visible core probe relies on `WHO_AM_I` instead.
