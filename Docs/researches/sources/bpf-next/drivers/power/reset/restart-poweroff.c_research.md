# Research: sources/bpf-next/drivers/power/reset/restart-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/restart-poweroff.c`
Purpose: fallback poweroff implementation for boards that can only restart and rely on boot firmware to hold the machine down.

Important symbols/config: handler sets global `reboot_mode = REBOOT_HARD` and calls `machine_restart(NULL)`; registered as low-priority poweroff.

Dependencies/integration: generic reboot path and sys_off framework.

Risks/study notes: this is not a true power-off path; the module author string is malformed (`<...ch"` missing `>`), which is harmless to runtime behavior but notable.
