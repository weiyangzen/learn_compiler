# Research: sources/binutils-gdb/gdb/guile/scm-pretty-print.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-pretty-print.c`
- Purpose: implements Guile-side pretty-printer registration and execution for GDB values, including printer lookup, string rendering, child iteration, and display-hint-based formatting.
- Important symbols: `<gdb:pretty-printer>` smob stores `name`, `enabled`, `lookup`; `<gdb:pretty-printer-worker>` stores `display_hint`, `to_string`, `children`; `ppscm_find_pretty_printer` searches objfile, then progspace, then global printer lists; `gdbscm_apply_val_pretty_printer` is the extension hook GDB calls while printing values.
- Dependencies/integration: consumes objfile/progspace printer lists via `ofscm_objfile_smob_pretty_printers` and `psscm_pspace_smob_pretty_printers`; converts between Scheme and core GDB values via `vlscm_*`; uses iterator and lazy-string helpers for child traversal and string display.
- Risks: arbitrary Scheme code runs during printing, so this file does heavy type validation and exception wrapping; malformed printer lists or wrong return types become printed `<gdb:exception>` diagnostics instead of hard failures; map formatting assumes children arrive in alternating key/value order.
- Study notes: `to_string` may return `#f`, string, lazy string, or `<gdb:value>`; bad display hints are non-fatal and downgraded to `HINT_NONE`; memory errors get special user-facing formatting (`<error reading variable...>`) instead of full stack-style exception output.
