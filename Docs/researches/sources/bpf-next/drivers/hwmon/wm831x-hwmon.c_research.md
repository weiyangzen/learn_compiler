# Research: sources/bpf-next/drivers/hwmon/wm831x-hwmon.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwmon/wm831x-hwmon.c`
Platform hwmon shim for WM831x PMIC AUXADC channels. The file is intentionally small: `show_voltage()`, `show_chip_temp()`, and `show_label()` expose AUXADC-derived inputs/labels, while `wm831x_hwmon_probe()` registers a managed hwmon device with static attribute groups. It depends on the WM831x MFD core and AUXADC helpers rather than direct register access. Study focus is ABI mapping: most channels are reported as `in*`, PMIC temperature is converted to millidegree Celsius, and battery temperature is deliberately exported as a voltage because the conversion depends on external circuitry.
