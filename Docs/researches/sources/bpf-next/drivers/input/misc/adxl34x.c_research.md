# Research: sources/bpf-next/drivers/input/misc/adxl34x.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/adxl34x.c`
- Purpose: full ADXL345/346 accelerometer driver: register setup, IRQ handling, sysfs controls, input registration, PM, and calibration.
- Important symbols: large register/bitfield map, `struct adxl34x`, default platform config `adxl34x_default_init`, sysfs attributes `disable`, `calibrate`, `rate`, `autosleep`, `position`, and exported `adxl34x_probe()` / `adxl34x_pm`.
- Dependencies: bus ops from `adxl34x.h`, Linux input subsystem, platform data from `linux/input/adxl34x.h`.
- Integration role: central implementation used by both I2C and SPI frontends; handles tap/free-fall/activity/orientation events plus streaming XYZ data.
- Risks: `adxl34x_get_triple()` ignores the return value from `read_block()`, so failed reads still flow into cached/sample state; capability setup for orientation keys happens after `input_register_device()`, which is unusual and worth checking against input-core expectations.
- Study notes: event path is IRQ-driven and multiplexes many device features; power state is tied to input open/close plus suspend/resume and a writable `disable` sysfs knob.
