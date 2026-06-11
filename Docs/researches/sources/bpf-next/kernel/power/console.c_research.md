# Research: sources/bpf-next/kernel/power/console.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/power/console.c`
- Purpose: suspend/resume console VT switching support, with per-device registration of whether a switch is required.
- Important symbols: `pm_vt_switch_required()`, `pm_vt_switch_unregister()`, `pm_prepare_console()`, `pm_restore_console()`, internal `pm_vt_switch()` policy helper.
- Dependencies: VT/console APIs (`vt_move_to_console`, `vt_kmsg_redirect`), device tracking list, and `console_suspend_enabled`.
- Integration role: lets graphics/console-related drivers opt into switchless suspend/resume when safe, reducing flicker and latency.
- Risks and study notes: default behavior is conservative. If no driver has registered, or console suspend is disabled, VT switching still happens. State is global and mutex-protected, with `vt_switch_done` preventing mismatched restore logic.
