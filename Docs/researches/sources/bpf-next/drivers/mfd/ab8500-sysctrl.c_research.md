# Research: sources/bpf-next/drivers/mfd/ab8500-sysctrl.c

Source group: `group-002284-e4510d47e2e8`
Grouped report: `Docs/researches/groups/group-002284-e4510d47e2e8_research.md`

## `sources/bpf-next/drivers/mfd/ab8500-sysctrl.c`
- Purpose: system-control child driver for AB8500, providing exported sysctrl register accessors and the platform power-off implementation.
- Important symbols: global `sysctrl_dev`; `ab8500_power_off()` optionally reboots into `"charging"` if charger plus known battery are present, otherwise sets `AB8500_STW4500CTRL1_SWOFF`; `ab8500_sysctrl_read()` / `ab8500_sysctrl_write()` are exported wrappers over ABX500 register helpers.
- Dependencies: ABX500 register API, power-supply class (`ab8500_ac`, `ab8500_usb`, `ab8500_btemp`), `machine_restart()`, legacy `pm_power_off`.
- Integration role: binds as an MFD child and becomes the system-wide power-off backend for AB8500 platforms.
- Risks: single global `sysctrl_dev` and global `pm_power_off` mean only one active instance is really supported; charger detection relies on hard-coded power-supply names; the shutdown path blocks signals and performs low-level register writes late in system teardown.
- Study notes: only SYS_CTRL1 and SYS_CTRL2 banks are accepted; missing parent binding surfaces as `-EPROBE_DEFER`.
