# Research: sources/bpf-next/drivers/hwmon/wm8350-hwmon.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwmon/wm8350-hwmon.c`
Platform hwmon wrapper for WM8350 AUXADC readings, exposing three named voltages (`USB`, `Battery`, `Line`). Important pieces are `show_voltage()`, `show_label()`, the `WM8350_NAMED_VOLTAGE` macro expansion, and probe-time registration through `devm_hwmon_device_register_with_groups()`. Dependencies are the WM8350 MFD/comparator interfaces and standard hwmon sysfs helpers. This file is low-complexity; the main study note is that it is an adapter layer from PMIC ADC services to stable hwmon naming rather than a standalone sensor driver.
