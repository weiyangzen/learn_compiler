# Research: sources/bpf-next/drivers/power/Kconfig

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/Kconfig`
Purpose: top-level power-driver menu fanout.

Important symbols/config: simply `source`s `drivers/power/reset/Kconfig`, `drivers/power/sequencing/Kconfig`, and `drivers/power/supply/Kconfig`.

Dependencies/integration: this is the entry point that makes reset, sequencing, and supply driver menus visible in Kconfig.

Risks/study notes: no logic here beyond menu composition.
