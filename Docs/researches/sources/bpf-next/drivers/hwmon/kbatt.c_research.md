# Research: sources/bpf-next/drivers/hwmon/kbatt.c

Source group: `group-001886-b998161f702f`
Grouped report: `Docs/researches/groups/group-001886-b998161f702f_research.md`

## `sources/bpf-next/drivers/hwmon/kbatt.c`
- Purpose: KEBA auxiliary-bus driver exposing a battery-under-load alarm from an FPGA battery monitoring block.
- Important symbols/config: `KBATT_CONTROL_REG`, `KBATT_STATUS_REG`, `KBATT_CONTROL_BAT_TEST`, `KBATT_STATUS_BAT_OK`, cached timing fields `next_update`/`alarm`, and `kbatt_alarm()` as the real workhorse.
- Dependencies/integration: auxiliary bus (`keba.batt`), MMIO via `devm_ioremap_resource()`, hwmon `with_info`, and a device-managed mutex.
- Risks: every refresh actively switches a test load on, sleeps for `100 ms`, samples status, then switches load off; result is cached for `10 * HZ`, so readers do not get instantaneous state; only one hwmon attribute exists, and the read path assumes that narrow contract.
- Study notes: the driver intentionally models the battery as `in0_min_alarm` only. `kbatt_read()` ignores most of its selector arguments because nothing else is visible.
