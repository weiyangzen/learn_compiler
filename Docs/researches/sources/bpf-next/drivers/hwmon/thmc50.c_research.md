# Research: sources/bpf-next/drivers/hwmon/thmc50.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/thmc50.c`
- Purpose: hwmon driver for THMC50 and ADM1022-compatible chips, exposing 2-3 temperature channels plus one analog fan-output PWM-style control.
- Important symbols: `thmc50_update_device()` reads live temps, min/max limits, critical limits, analog output, and alarm status, choosing between programmed critical registers and defaults; `thmc50_detect()` can enable ADM1022 temp3 mode based on the `adm1022_temp3` module parameter.
- Dependencies/integration: SMBus byte-data detection checks manufacturer/revision/config, probe initializes output/config state, and sysfs groups are expanded with a temp3 group only when ADM1022 second-remote mode is enabled.
- Risks/study notes: Detect path mutates hardware configuration for selected ADM1022 devices; the driver comment notes the mirror status register is unsuitable because it does not clear alarms; analog output writes also toggle the fan-off bit in config.
