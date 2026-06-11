# Research: sources/bpf-next/drivers/hwmon/qnap-mcu-hwmon.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/qnap-mcu-hwmon.c`
- Purpose: hwmon/thermal bridge for QNAP MCU-managed fan and temperature sensors.
- Important symbols: `qnap_mcu_exec()`-based ASCII commands query RPM (`"@FA"`), PWM (`"@FZ0"`), set PWM (`"@FW0"`), and temperature (`"@T3"`); `fan_cooling_levels` is read from a `fan-0` child firmware node.
- Dependencies/config: QNAP MCU MFD interface, hwmon, thermal, firmware-node property APIs.
- Integration role: probe pulls PWM limits from the parent MCU variant, forces max fan PWM initially, registers hwmon channels, and optionally exposes the fan as a thermal cooling device if cooling levels exist.
- Risks/study notes: reply validation is only prefix-based and assumes fixed message layouts; temperature masks off an unknown high bit by convention; writing PWM clamps nonzero values to board-specific min/max bounds.
