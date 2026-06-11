# Research: sources/bpf-next/drivers/hwmon/abituguru.c

Source group: `group-001878-ed3e7d1a74c8`
Grouped report: `Docs/researches/groups/group-001878-ed3e7d1a74c8_research.md`

## `sources/bpf-next/drivers/hwmon/abituguru.c`
- Purpose: hwmon platform driver for early Abit uGuru chips (rev1/rev2), exposing voltage, temperature, fan, and PWM control via ISA I/O ports at `0x00e0`; control of CPU/RAM voltage/frequency is explicitly unsupported.
- Important symbols/config: bank/register protocol constants (`ABIT_UGURU_*BANK`, `*_STATUS_*`), polling/retry knobs (`WAIT_TIMEOUT`, `MAX_RETRIES`, `MAX_TIMEOUTS`), sensor typing enums, scaling tables for bank1/bank2/PWM, and module params `force`, `bank1_types[]`, `fan_sensors`, `pwms`, `verbose`.
- Core logic: low-level transaction helpers `abituguru_wait`, `abituguru_ready`, `abituguru_send_address`, `abituguru_read`, `abituguru_write`; destructive-but-restored type probing in `abituguru_detect_bank1_sensor_type`; heuristic detection of fan sensor/PWM counts; dynamic construction of sysfs attributes from sensor templates.
- Dependencies/integration: uses raw port I/O (`inb/outb`), DMI vendor check, platform device/driver registration, suspend/resume PM hooks, and classic hwmon/sysfs file creation rather than `hwmon_device_register_with_info`.
- Risks/study notes: detection is heuristic and touches live hardware settings before restoring them; many paths tolerate transient timeouts and can return cached/stale data; sysfs name buffer sizing is manual; probe order intentionally mirrors BIOS/UI ordering, so sensor numbering is not simple register order.
