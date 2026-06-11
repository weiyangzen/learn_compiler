# Research: sources/bpf-next/drivers/platform/arm64/huawei-gaokun-ec.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/arm64/huawei-gaokun-ec.c`
Huawei Matebook E Go EC transport and service driver: it wraps Huawei’s “magic sequence” EC protocol, exports helpers for battery/smart-charge/UCSI subdrivers, exposes `fn_lock` sysfs, registers hwmon temperature channels, emits lid events, supports suspend/resume standby commands, and spawns auxiliary devices for PSY/UCSI. Key pieces are `gaokun_ec_request()`, the exported `gaokun_ec_*` APIs, `gaokun_aux_init()`, and `gaokun_ec_irq_handler()`. Dependencies are I2C, auxiliary bus, notifier chains, hwmon, input, and platform data headers for shared ABI constants. Risks/study notes: partial I2C transfers are returned as positive integers instead of normalized errors; resume clears `suspended` even after repeated write failures; IRQ lid handling depends on an external `gaokun_ec_psy_read_byte()` helper not visible here.
