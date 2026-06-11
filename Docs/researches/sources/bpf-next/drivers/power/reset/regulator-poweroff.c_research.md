# Research: sources/bpf-next/drivers/power/reset/regulator-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/regulator-poweroff.c`
Purpose: low-priority generic poweroff by force-disabling a regulator.

Important symbols/config: probe gets a regulator named `"cpu"` and registers a low-priority `SYS_OFF_MODE_POWER_OFF`; handler uses `regulator_force_disable()`, waits 3s, and warns if power remains on.

Dependencies/integration: regulator consumer API and sys_off.

Risks/study notes: assumes cutting that regulator is safe and sufficient; low priority is intentional so it does not override more specific platform poweroff drivers.
