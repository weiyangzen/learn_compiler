# Research: sources/bpf-next/drivers/power/Makefile

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/Makefile`
Purpose: top-level build routing for power drivers.

Important symbols/config: `obj-$(CONFIG_POWER_RESET) += reset/`, `obj-$(CONFIG_POWER_SEQUENCING) += sequencing/`, `obj-$(CONFIG_POWER_SUPPLY) += supply/`.

Dependencies/integration: ties the Kconfig booleans/tristates to subdirectory builds.

Risks/study notes: no local logic; it shows reset and sequencing are independently selectable.
