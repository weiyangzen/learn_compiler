# Research: sources/bpf-next/drivers/hwmon/sht15.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/sht15.c`
- Purpose: bit-banged GPIO platform driver for Sensirion SHT1x temperature/humidity sensors with optional CRC checking and regulator-aware temperature compensation.
- Important symbols: low-level protocol helpers implement start/reset/ACK/read/write timing over GPIOs; `sht15_measurement()` uses GPIO interrupt completion to wait for sensor readiness; `sht15_calc_temp()` interpolates a supply-voltage-dependent offset and `sht15_calc_humid()` applies temperature compensation.
- Dependencies/config: GPIO descriptors, IRQs, regulator consumer/notifier, workqueues, manual sysfs attributes plus `hwmon_device_register`.
- Integration role: probe optionally enables `vcc`, requests GPIOs/IRQ, issues connection and soft reset, then exposes temp, humidity, battery-fault, and heater controls.
- Risks/study notes: concurrency is nontrivial because workqueue, IRQ, wait queue, and regulator notifier all interact; CRC failures trigger soft reset and attempt to restore config; humidity/temperature are cached for 1 second to limit sensor activity.
