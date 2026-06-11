# Research: sources/bpf-next/drivers/watchdog/db8500_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/db8500_wdt.c`
- Purpose: ST-Ericsson DB8500 watchdog wrapper over PRCMU firmware APIs controlling the A9 watchdogs.
- Key symbols/config: param `timeout`, `nowayout`, fixed global `watchdog_device db8500_wdt`, PRCMU calls `enable/disable/kick/load/config_a9wdog`.
- Dependencies/integration: depends entirely on `linux/mfd/dbx500-prcmu.h`; probe disables “auto off on sleep”, loads initial timeout in milliseconds, and registers a single watchdog device.
- Risks/study notes: `db8500_wdt_set_timeout()` restarts hardware but does not update `wdd->timeout` in this file; global `timeout` variable is reset to 600 in probe, overriding module-param value at least locally; suspend/resume fully reconfigure watchdog around CPU1 sleep behavior.
