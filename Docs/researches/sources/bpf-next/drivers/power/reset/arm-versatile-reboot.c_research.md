# Research: sources/bpf-next/drivers/power/reset/arm-versatile-reboot.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/arm-versatile-reboot.c`
Purpose: restart handler for ARM Integrator/Versatile/RealView families via syscon registers.

Important symbols/config: `enum versatile_reboot` selects machine-specific sequences from OF match data; `versatile_reboot()` writes unlock values and reset patterns to different offsets; `versatile_reboot_nb.priority = 192` makes it high-priority. Probe is `device_initcall()` and binds from compatible strings only.

Dependencies/integration: relies on `syscon_node_to_regmap()`, OF match data, restart-handler registration, and memory barrier `dsb()` after programming reset.

Risks/study notes: global `syscon_regmap` and `versatile_reboot_type` assume one active instance; no capability probing beyond compatible match, so studying the exact register sequences per board family matters.
