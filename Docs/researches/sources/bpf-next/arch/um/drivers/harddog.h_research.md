# Research: sources/bpf-next/arch/um/drivers/harddog.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/harddog.h`
Purpose: host helper interface for the UML watchdog driver.

Important symbols/configuration: `start_watchdog`, `stop_watchdog`, `ping_watchdog`.

Dependencies/integration: implemented in `harddog_user.c`, called by `harddog_kern.c`, optionally exported by `harddog_user_exp.c`.

Risks/study notes: the API is intentionally minimal; all policy is in the kernel-side miscdevice layer.
