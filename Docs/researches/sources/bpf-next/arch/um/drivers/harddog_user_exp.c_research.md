# Research: sources/bpf-next/arch/um/drivers/harddog_user_exp.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/harddog_user_exp.c`
Purpose: conditional symbol export wrapper for watchdog host-helper functions.

Important symbols/configuration: `EXPORT_SYMBOL(start_watchdog/stop_watchdog/ping_watchdog)` only when `CONFIG_UML_WATCHDOG` is modular.

Dependencies/integration: supports module linkage when the watchdog driver is built as a module.

Risks/study notes: none beyond standard export visibility; it exists purely for modular builds.
