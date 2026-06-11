# Research: sources/bpf-next/drivers/hwmon/nct6694-hwmon.c

Source group: `group-001891-f583dee579ff`
Grouped report: `Docs/researches/groups/group-001891-f583dee579ff_research.md`

## `sources/bpf-next/drivers/hwmon/nct6694-hwmon.c`
- Purpose: hwmon frontend for NCT6694 accessed through an MFD USB transport, exposing 16 voltage, 26 temperature, 10 fan, and 10 PWM channels via the generic hwmon `read/write/is_visible` API.
- Important symbols/config: packed transport payloads (`nct6694_hwmon_control`, `nct6694_hwmon_alarm`, `nct6694_pwm_control`), report/command offsets like `NCT6694_VIN_IDX()` and `NCT6694_TIN_IDX()`, cached enable/frequency block `hwmon_en`, and the static `nct6694_info[]` channel capability table.
- Dependencies: relies on parent MFD data (`struct nct6694 *`) plus unseen `nct6694_read_msg()`/`nct6694_write_msg()` and `struct nct6694_cmd_header` from `linux/mfd/nct6694.h`; uses hwmon-with-info registration rather than manual sysfs templates.
- Integration role: probe allocates small scratch buffers (`rpt` and `msg` unions), snapshots the hwmon control block, forces alarm mode to `NCT6694_HWMON_REALTIME_IRQ`, then serves sysfs reads/writes by issuing USB messages on demand under a mutex.
- Risks: every limit/alarm read pulls the full alarm structure, so latency is transport-bound; the driver actively changes alarm mode at probe; channel enable state is cached in `hwmon_en`, so out-of-band firmware changes are not automatically re-read.
- Study notes: voltage uses simple 16 mV units, temperatures decode an 11-bit signed 8.3-style format, fan limits are big-endian 16-bit, and a visible robustness bug exists in `nct6694_temp_write()` for `hwmon_temp_max_hyst` because it ignores the return value from `nct6694_read_msg()` before using the buffer.
