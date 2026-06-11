# Research: sources/bpf-next/drivers/hwmon/nzxt-smart2.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/nzxt-smart2.c`
- Purpose: reverse-engineered HID hwmon driver for NZXT Smart Device V2 / RGB & Fan Controller, exposing per-channel fan RPM, duty, voltage, current, and update interval control.
- Important symbols: packed report structs (`fan_config_report`, `fan_status_report`, `set_fan_speed_report`) document the reverse-engineered protocol; `struct drvdata` combines waitqueue-backed state flags, a mutex-protected output buffer, and cached measurements; `handle_fan_config_report()` and `handle_fan_status_report()` populate runtime state from input reports.
- Configuration/dependencies: HID raw events and output reports; update interval is configurable through `hwmon_chip_update_interval`; channel count is fixed to 3 although report layout reserves 8 slots.
- Integration role: converts asynchronous HID status plus one-shot fan-detect and fan-set commands into a stable hwmon ABI that is friendly to `pwmconfig`/`fancontrol`, including writable `pwm*_enable` behavior as a compatibility workaround.
- Risks: initialization ordering matters because fan-detect resets PWM values, so status reports are ignored until config arrives; reads may block waiting for first config/status report; write paths optimistically update cached duty immediately, so short-term reported state can diverge from hardware if a command is ignored.
- Study notes: good example of a driver explicitly shaped around userspace tool behavior, not just hardware capability.
