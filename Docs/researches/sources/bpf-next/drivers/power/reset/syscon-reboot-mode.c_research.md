# Research: sources/bpf-next/drivers/power/reset/syscon-reboot-mode.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/syscon-reboot-mode.c`
Purpose: syscon-backed reboot-mode storage driver.

Important symbols/config: probe gets parent regmap, `offset`, optional `mask` defaulting to all-ones, and registers a reboot-mode backend whose `write()` performs `regmap_update_bits()`.

Dependencies/integration: syscon parent, reboot-mode core, OF properties.

Risks/study notes: unlike `qcom-pon`, there is no built-in shifting or encoding layer; DT-provided magic values must already match the mask/bit placement.
