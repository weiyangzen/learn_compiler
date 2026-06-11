# Research: sources/bpf-next/drivers/mfd/madera-spi.c

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/madera-spi.c`
Purpose: SPI transport frontend for Madera codecs; mirrors the I2C frontend with SPI-specific regmap initialization.

Important symbols/configuration:
- Uses `spi_get_device_match_data()` to obtain `enum madera_type`.
- Selects variant-specific `*_spi_regmap` configs for both 16-bit and 32-bit maps.
- Populates `madera` state and calls `madera_dev_init()`.

Dependencies/integration:
- Depends on the same core abstractions as the I2C file: `madera_pm_ops`, `madera_of_match`, bus-independent init/exit.
- Remove uses `spi_get_drvdata()` and calls `madera_dev_exit()`.

Risks:
- Same compile-time support gating as the I2C frontend.
- Driver name is still `"madera"`, so bus type is the main differentiation.

Study notes:
- Reading this together with `madera-i2c.c` shows the bus/core split cleanly.
- All substantive power/reset/child logic lives in `madera-core.c`.
