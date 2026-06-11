# Research: sources/bpf-next/drivers/hwmon/raspberrypi-hwmon.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/raspberrypi-hwmon.c`
- Purpose: platform hwmon driver that surfaces Raspberry Pi firmware undervoltage state as an alarm.
- Important symbols: `UNDERVOLTAGE_STICKY_BIT`; `rpi_firmware_get_throttled()` clears sticky bits via firmware property call and emits hwmon notifications when the undervoltage state changes.
- Dependencies/config: Raspberry Pi firmware interface, delayed work, hwmon notification API, PM callbacks.
- Integration role: probe registers a single `in_lcrit_alarm` channel and starts a 2-second polling loop; suspend cancels polling and resume restarts it immediately.
- Risks/study notes: only the sticky undervoltage bit is exposed, not current voltage or broader throttling fields; comments note polling faster than 100 ms is unreliable because of sticky-bit behavior.
