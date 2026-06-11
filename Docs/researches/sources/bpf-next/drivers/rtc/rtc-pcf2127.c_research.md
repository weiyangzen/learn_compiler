# Research: sources/bpf-next/drivers/rtc/rtc-pcf2127.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pcf2127.c`
- Purpose: multi-variant RTC driver for NXP `PCF2127`, `PCF2129`, and `PCF2131`, supporting RTC time/alarm, watchdog, tamper timestamps, optional NVMEM, and both I2C/SPI transports.
- Important symbols/config: `struct pcf21xx_config` drives per-chip register layout/capabilities; `struct pcf21xx_ts_config` describes timestamp inputs; `pcf21xx_cfg[]` is the central variant table; `pcf2127_rtc_ops` and watchdog ops bind into the RTC/watchdog subsystems.
- Dependencies: `regmap`, `rtc`, `watchdog`, `nvmem`, OF match data, I2C/SPI bus glue. I2C uses a custom `regmap_bus` because register reads require a STOP between address write and data read.
- Integration role: one common core `pcf2127_probe()` is reused by both transport drivers; it allocates the RTC, sets variant-specific alarm/timestamp sysfs groups, configures watchdog mode, interrupt routing, and registers optional battery-backed SRAM as NVMEM.
- Risks: the hardware quirk “reading `CTRL2` stops/resets watchdog value” shapes much of the code; callers must re-ping via `pcf2127_wdt_active_ping()`. `pcf2127_watchdog_init()` is called without checking its return value in `pcf2127_probe()`, so watchdog init/registration failures can be silently ignored.
- Study notes: `PCF2131` is materially different: different register map, four timestamps, interrupt mask registers, special STOP/CPR sequence for writes, and different SPI flag behavior. The `timestamp{0..3}` sysfs API is the userspace hook for tamper capture.
