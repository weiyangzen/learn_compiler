# Research: sources/bpf-next/drivers/thermal/testing/command.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/testing/command.c`
- Purpose: debugfs command frontend for the thermal testing facility.
- Important symbols: `enum tt_commands`, `tt_command_strings[]`, `tt_command_process()`, `tt_command_write()`, module init/exit creating `/sys/kernel/debug/thermal-testing/command`.
- Dependencies: debugfs and zone-management functions declared in `thermal_testing.h`.
- Integration role: parses small text commands like `addtz`, `deltz:<id>`, `tzaddtrip:<id>`, `tzreg:<id>`, `tzunreg:<id>` and dispatches to `zone.c`.
- Risks: fixed `TT_COMMAND_SIZE` of 16 limits command length; parser is simple `:` splitting with no whitespace/format robustness beyond `strim()`.
- Study notes: comments document the intended end-to-end test workflow better than the code itself; this file is the control plane, not the state machine.
