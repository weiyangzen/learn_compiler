# Research: sources/bpf-next/drivers/misc/lis3lv02d/Kconfig

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lis3lv02d/Kconfig`
- Purpose: Kconfig for LIS3LV02D-family accelerometer support over SPI and I2C.
- Important symbols/configuration:
  - `CONFIG_SENSORS_LIS3_SPI`: depends on `!ACPI && SPI_MASTER && INPUT`, selects shared core.
  - `CONFIG_SENSORS_LIS3_I2C`: depends on `I2C && INPUT`, selects shared core.
- Dependencies/integration:
  - Both transport drivers depend on the common `SENSORS_LIS3LV02D` core.
- Risks:
  - SPI path explicitly excludes ACPI, reflecting transport/platform assumptions in the implementation.
- Study notes:
  - Help text documents both sysfs exposure and joystick/input-device behavior.
