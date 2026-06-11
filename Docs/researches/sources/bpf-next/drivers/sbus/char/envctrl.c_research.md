# Research: sources/bpf-next/drivers/sbus/char/envctrl.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/envctrl.c`
- Purpose: older Sun SME environment-monitoring driver exposing `/dev/envctrl`, handling temperature/voltage/fan/global-address monitoring over a PCF8584-based I2C controller and running a watchdog thread for CPU overtemperature shutdown.
- Important symbols: extensive PCF8584 control/status constants, monitor-type enums, `struct i2c_child_t`, `envctrl_i2c_read_*` primitives, translation-table handling, `envctrl_read()/ioctl()`, child initialization helpers, and `kenvctrld()`.
- Dependencies: miscdevice interface, raw MMIO I2C access, OF properties (`translation`, `tables`, `channels-description`, `channels-in-use`, warning/shutdown temp), and orderly poweroff.
- Integration role: monolithic legacy driver combining bus access, firmware property decoding, userspace API, and thermal shutdown policy.
- Risks: many global statics (`i2c`, `i2c_childlist`, thresholds, `read_cpu`) make the driver single-instance and not concurrency-friendly; user API uses `file->private_data` as command selector, so read semantics depend on prior ioctl; parsing/translation tables trust firmware-provided layouts; I2C polling loops busy-wait.
- Study notes: there are two monitoring models here: on-demand miscdevice reads for userspace and an internal `kenvctrld` thread that only watches CPU temperature against `shutdown_temperature`.
