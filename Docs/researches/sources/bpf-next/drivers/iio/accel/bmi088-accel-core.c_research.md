# Research: sources/bpf-next/drivers/iio/accel/bmi088-accel-core.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/bmi088-accel-core.c`
Core IIO driver for Bosch BMI085/BMI088/BMI090L accelerometers, handling chip reset/ID matching, power sequencing, runtime PM, raw accel/temp reads, scale/ODR configuration, and direct-mode registration. Important symbols are `bmi088_regmap_conf`, `bmi088_accel_chip_info_tbl`, `bmi088_accel_core_probe/remove`, runtime PM ops export, sample-frequency and scale tables, and helper routines for power-up/down and register decoding. Dependencies are regmap, IIO direct-mode APIs, runtime PM, and the transport-neutral declarations from `bmi088-accel.h`; unlike BMC150, this file does not implement triggers/events/FIFO exposure. Integration role: I2C/SPI frontends only supply `regmap`, IRQ, and an expected `enum bmi_device_type`, while this core performs actual chip detection and presents a simple accelerometer/temp device. Risks/study notes: chip-ID mismatches only warn and fall back to detected IDs when possible; SPI requires dummy reads before/after reset to enable the interface; and the `irq` parameter is currently unused in the visible core logic.
