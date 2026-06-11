# Research: sources/bpf-next/drivers/hwmon/gsc-hwmon.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/gsc-hwmon.c`
Purpose: Gateworks System Controller hwmon frontend that dynamically builds voltage, temperature, and fan channels from platform data or DT child nodes.

Important symbols/configuration: `struct gsc_hwmon_data` holds per-type channel pointer arrays plus dynamically built `hwmon_channel_info` config arrays; `gsc_hwmon_get_devtree_pdata()` parses child nodes with `label`, `reg`, `gw,mode`, optional divider and offset properties, plus an optional sibling fan-controller base address; `gsc_hwmon_read()` performs mode-specific scaling for raw ADC voltage, temperature, fan, and direct 16/24-bit voltage modes.

Dependencies/integration: built on a custom `regmap_bus` that forwards reads/writes to `gsc_read`/`gsc_write` from the parent MFD. Registers with `devm_hwmon_device_register_with_info()`, and if `fan_base` exists it attaches an extra group exposing six fixed `pwm1_auto_point*_temp/pwm` attributes backed by regmap bulk access.

Risks: channel limits are fixed at 16 per type; excess channels are rejected. Temperature conversion treats values above `0x8000` as negative using manual wrap logic, so correctness depends on the controller’s exact encoding. The extra PWM auto-point interface is hard-coded for one fan controller layout.

Study notes: strong example of dynamic `hwmon_chip_info` construction from firmware description instead of compile-time channel tables. The per-mode scaling logic is the main part worth tracing.
