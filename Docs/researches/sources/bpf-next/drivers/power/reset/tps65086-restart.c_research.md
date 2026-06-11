# Research: sources/bpf-next/drivers/power/reset/tps65086-restart.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/tps65086-restart.c`
Purpose: restart-only handler for the TPS65086 PMIC.

Important symbols/config: handler writes `TPS65086_FORCESHUTDN`, waits 200 ms, and warns if the system did not restart; probe gets parent `struct tps65086` and registers a high-priority restart sys_off handler.

Dependencies/integration: parent MFD/regmap and sys_off.

Risks/study notes: the restart path relies on board-level interpretation of the PMIC shutdown/reset behavior; there is no separate poweroff implementation here.
