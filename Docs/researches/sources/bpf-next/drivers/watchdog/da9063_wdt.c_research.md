# Research: sources/bpf-next/drivers/watchdog/da9063_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/da9063_wdt.c`
- Purpose: Dialog DA9063 PMIC watchdog driver, similar to DA9062 but using DA9063 register definitions and `struct da9063` state.
- Key symbols/config: `wdt_timeout[]`, `DA9063_RESET_PROTECTION_MS`, `da9063_wdt_update_timeout()` disables then re-enables watchdog to change timeout, restart path uses raw SMBus write of `DA9063_SHUTDOWN`.
- Dependencies/integration: parent `struct da9063`, regmap, optional `dlg,use-sw-pm`; probe reads preconfigured timeout, calls `watchdog_init_timeout()`, then always calls `da9063_wdt_set_timeout()` to normalize the buffered timeout value.
- Risks/study notes: `set_timeout()` only touches hardware if watchdog is active, otherwise it just updates buffered `wdd->timeout`; like DA9062, ping is suppressed after `SYSTEM_RUNNING`; restart/suspend behavior relies on low-level I2C access rather than regmap in late stages.
