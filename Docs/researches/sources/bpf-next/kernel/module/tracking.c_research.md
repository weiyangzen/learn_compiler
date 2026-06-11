# Research: sources/bpf-next/kernel/module/tracking.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/tracking.c`
- Purpose: track unloaded tainted modules for diagnostics.
- Important symbols: `unloaded_tainted_modules` list, `try_add_tainted_module()`, `print_unloaded_tainted_modules()`, optional debugfs seq file setup.
- Behavior: records module name, taint mask, and unload count when a tainted module is freed; coalesces repeated unloads of the same name/taint combination.
- Dependencies/integration: called from `free_module()` in `main.c`; exports both printk output and `debugfs/modules/unloaded_tainted`.
- Risks/study notes: list growth is unbounded in the visible code; this is acceptable for diagnostics but worth noting.
