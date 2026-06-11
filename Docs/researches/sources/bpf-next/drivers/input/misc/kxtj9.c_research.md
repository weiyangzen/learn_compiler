# Research: sources/bpf-next/drivers/input/misc/kxtj9.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/kxtj9.c`
- Purpose: I2C accelerometer driver for Kionix KXTJ9, supporting either IRQ-driven data-ready mode or polled input mode.
- Important symbols/config: Register constants (`CTRL_REG1`, `DATA_CTRL`, `INT_CTRL1`), ODR lookup table `kxtj9_odr_table[]`, platform data contract `struct kxtj9_platform_data`, and device state in `struct kxtj9_data` including cached control bytes and axis mapping/negation.
- Dependencies: SMBus byte ops plus raw I2C transfers, input core with optional polling, platform data from board code (`include/linux/input/kxtj9.h`), PM sleep ops, IRQ threading.
- Integration role: `probe()` validates bus capabilities and platform data, runs optional board init hooks, verifies `WHO_AM_I`, sets up the input device, chooses polling or IRQ mode based on `client->irq`, and exposes a `poll` sysfs attribute only in IRQ mode. Open/close power the device on/off around active use.
- Risks: The driver still relies entirely on platform data, not firmware properties. `kxtj9_report_acceleration_data()` continues processing after a read error, so stale/undefined `acc_data` could be reported. `kxtj9_set_poll()` ignores the return value of `kxtj9_update_odr()`, so sysfs writes may appear successful even if hardware programming fails.
- Study notes: Key design split is “IRQ mode reports on hardware DRDY; polling mode uses input polling and adjusts ODR dynamically.” Power sequencing is simple: clear PC1 before reprogramming, then restore it.
