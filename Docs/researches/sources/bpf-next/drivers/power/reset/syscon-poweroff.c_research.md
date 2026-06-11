# Research: sources/bpf-next/drivers/power/reset/syscon-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/syscon-poweroff.c`
Purpose: generic DT-driven poweroff through a syscon register update.

Important symbols/config: probe resolves regmap from a `"regmap"` phandle or parent syscon, reads `offset`, `value`, and optional `mask` with legacy compatibility, then registers a poweroff sys_off handler that calls `regmap_update_bits()`.

Dependencies/integration: syscon/regmap and OF properties.

Risks/study notes: old binding compatibility means `mask` may actually be interpreted as the value if `value` is absent; there is no post-write verification beyond a 1s delay and emergency log.
