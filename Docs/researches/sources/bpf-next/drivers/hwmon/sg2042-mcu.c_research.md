# Research: sources/bpf-next/drivers/hwmon/sg2042-mcu.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/sg2042-mcu.c`
- Purpose: I2C hwmon/debugfs driver for Sophgo SG2042 board-management MCU telemetry and thermal policy control.
- Important symbols: temp channels map to `REG_SOC_TEMP` and `REG_BOARD_TEMP`; writable thresholds use `REG_CRITICAL_TEMP` and `REG_REPOWER_TEMP`; extra sysfs attributes expose reset counters, uptime, reset reason, and repower policy.
- Dependencies/config: SMBus byte/block ops, hwmon, debugfs, mutex with `guard(mutex)`.
- Integration role: probe checks adapter features, registers two temperature channels plus device groups, then adds debugfs views for firmware/PCB/board/MCU identity.
- Risks/study notes: only channel 0 exposes writable critical/hysteresis controls; write path enforces `crit_temp >= hyst_temp` to avoid repower loops; `uptime` assumes a 2-byte little-endian counter and no rollover handling.
