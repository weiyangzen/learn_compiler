# Research: sources/bpf-next/drivers/watchdog/sl28cpld_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/sl28cpld_wdt.c`
Regmap-backed platform watchdog for a Kontron CPLD block, with optional assertion of a timeout pin and support for preserving an already-running watchdog. Important registers are `WDT_CTRL`, `WDT_TIMEOUT`, `WDT_KICK`, `WDT_COUNT`; `struct sl28cpld_wdt` carries `regmap`, register `offset`, and `assert_wdt_timeout`, while `sl28cpld_wdt_probe()` reads hardware status, initializes timeout from hardware/DT/module param, and reflects lock state into `nowayout`. Integration is purely through parent regmap and `devm_watchdog_register_device`; study risks are the global module param `nowayout` being mutated at runtime based on hardware lock state and the assumption that the parent regmap exists and is stable.
