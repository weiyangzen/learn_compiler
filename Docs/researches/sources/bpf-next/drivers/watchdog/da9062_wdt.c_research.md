# Research: sources/bpf-next/drivers/watchdog/da9062_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/da9062_wdt.c`
- Purpose: Dialog DA9062/DA9061 PMIC watchdog driver with watchdog-core integration, restart handler, optional suspend-time software power-management behavior, and timeout quantization.
- Key symbols/config: `wdt_timeout[]`, `dlg,use-sw-pm` device property, `da9062_wdt_update_timeout_register()` disables watchdog, waits 150–300 µs, then writes selector; `da9062_wdt_restart()` bypasses regmap and uses unlocked SMBus access.
- Dependencies/integration: parent `struct da9062` with regmap and I2C device; probe reads current hardware timeout, preserves bootloader-enabled watchdog by setting `WDOG_HW_RUNNING`, sets restart priority 128, and exposes PM callbacks conditioned by `use_sw_pm`.
- Risks/study notes: `use_sw_pm` only affects suspend/resume, not normal runtime; ping is suppressed during late shutdown/reboot to avoid blocking restart handler I2C access; timeout requests are rounded up to the next supported selector.
