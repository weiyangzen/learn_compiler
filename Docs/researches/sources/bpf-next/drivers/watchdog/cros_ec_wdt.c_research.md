# Research: sources/bpf-next/drivers/watchdog/cros_ec_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/cros_ec_wdt.c`
- Purpose: ChromeOS EC watchdog frontend that proxies watchdog commands to the embedded controller via `EC_CMD_HANG_DETECT`.
- Key symbols/config: `union cros_ec_wdt_data`, default timeout `30s`, EC commands `GET_STATUS`, `SET_TIMEOUT`, `RELOAD`, `CANCEL`, `CLEAR_STATUS`; `cros_ec_wdt_send_cmd()` builds a `cros_ec_command`.
- Dependencies/integration: depends on parent `cros_ec_dev` and EC protocol headers; probe reads boot status from EC, maps `EC_HANG_DETECT_AP_BOOT_EC_WDT` to `WDIOF_CARDRESET`, then clears status and registers a watchdog device.
- Risks/study notes: actual timeout limits come from EC protocol constants, not this driver; start/stop/ping failures are only debug-logged except during probe; suspend/resume explicitly stop/restart the EC watchdog if active.
