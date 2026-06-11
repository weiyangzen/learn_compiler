# Research: sources/bpf-next/drivers/watchdog/da9052_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/da9052_wdt.c`
- Purpose: Dialog DA9052 PMIC watchdog driver using PMIC register updates to program coarse timeout selections and feed the watchdog.
- Key symbols/config: `da9052_wdt_maps[]` maps user-visible seconds to register selectors, `DA9052_TWDMIN` minimum safe ping window, params `nowayout` and `timeout`, `jpast` stores last timeout programming time.
- Dependencies/integration: parent `struct da9052` MFD device with `da9052_reg_update/read`; probe derives bootstatus from PMIC fault log bits for watchdog/overheat/undervoltage conditions.
- Risks/study notes: ping path tries to respect minimum watchdog window but uses `mdelay(msec)` when `msec < DA9052_TWDMIN`, which appears inverted if the intent was to wait the *remaining* time; timeout changes require disable, `udelay(150)`, then re-enable; supported timeout values are sparse.
