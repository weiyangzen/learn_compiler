# Research: sources/bpf-next/drivers/power/reset/sc27xx-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/sc27xx-poweroff.c`
Purpose: Spreadtrum/Unisoc SC27xx PMIC poweroff using legacy global hooks.

Important symbols/config: global parent `regmap`; `pm_power_off` writes `SC27XX_SLP_CTRL` and `SC27XX_PWR_PD_HW`; a `syscore` shutdown hook offlines other CPUs first so slow regmap/SPI access does not race on shutdown.

Dependencies/integration: CPU hotplug, syscore framework, parent PMIC regmap, and old `pm_power_off`.

Risks/study notes: global singleton with no remove/unregister path; shutdown correctness depends on CPU offlining working late in the reboot/poweroff sequence.
