# Research: sources/bpf-next/drivers/base/power/generic_ops.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/power/generic_ops.c`
- Purpose: boilerplate dispatchers that forward PM callbacks from subsystems to a bound driver’s `dev_pm_ops`.
- Important symbols/config: `CALL_PM_OP` macro and wrappers like `pm_generic_runtime_suspend()`, `pm_generic_suspend()`, `pm_generic_resume_noirq()`, `pm_generic_complete()`. Gated by `CONFIG_PM` and `CONFIG_PM_SLEEP`.
- Dependencies/integration: used by buses/classes/types that want standard PM forwarding behavior instead of duplicating callback selection.
- Risks: intentionally thin; it only checks whether driver and operation exist. Any policy beyond direct forwarding must live elsewhere.
- Study notes: useful as a reference for what “generic PM forwarding” means in the driver core.
