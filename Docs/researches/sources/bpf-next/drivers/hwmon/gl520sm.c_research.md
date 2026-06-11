# Research: sources/bpf-next/drivers/hwmon/gl520sm.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/gl520sm.c`
Purpose: I2C hwmon driver for GL520SM, similar to `gl518sm` but with VID support and a fifth input that can be configured as either voltage (`in4`) or second temperature (`temp2`).

Important symbols/configuration: module parameter `extra_sensor_type` can force that shared channel mode; `struct gl520_data` stores `two_temps`, `vid`, `vrm`, alarms/beeps, and cached readings; `gl520_init_client()` determines VRM via `vid_which_vrm()`, configures chip mode, and normalizes alarm/beep masking; `gl520_update_device()` refreshes cache every 2 seconds.

Dependencies/integration: depends on SMBus byte/word accesses, `hwmon-vid` helpers for CPU VID conversion, and group-based sysfs registration. The fifth channel’s sysfs exposure is selected by adding either `gl520_group_temp2` or `gl520_group_in4`.

Risks: like `gl518sm`, many write helpers do not check SMBus write failures. The shared temp2/in4 register semantics make configuration-sensitive behavior easy to misunderstand. Alarm/beep bit 7 is reused for either `temp2_*` or `in4_*`, so tooling must match the active mode.

Study notes: this file pairs well with `hwmon-vid.c`; it is one of the visible users of automatic VRM detection. Also shows a mixed model: generic helpers for most attrs, hand-coded logic where register packing differs.
