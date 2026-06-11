# Research: sources/bpf-next/drivers/power/reset/spacemit-p1-reboot.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/spacemit-p1-reboot.c`
Purpose: SpacemiT P1 PMIC poweroff/restart driver using newer convenience registration helpers.

Important symbols/config: handlers set `PWR_CTRL2_SHUTDOWN` or `PWR_CTRL2_RST` in PMIC register `PWR_CTRL2`; probe calls `devm_register_power_off_handler()` and `devm_register_restart_handler()`.

Dependencies/integration: parent regmap and platform-device ID table.

Risks/study notes: simple and modern, but it assumes those convenience helper APIs exist in the target kernel baseline.
