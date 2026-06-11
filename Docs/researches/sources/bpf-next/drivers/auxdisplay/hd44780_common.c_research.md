# Research: sources/bpf-next/drivers/auxdisplay/hd44780_common.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/auxdisplay/hd44780_common.c`
Purpose: protocol- and controller-level logic shared across HD44780 transports, including init sequencing, DDRAM/CGRAM addressing, cursor/display mode management, and custom character programming. Important symbols are the command bit definitions, `hd44780_common_init_display()`, `hd44780_common_gotoxy()`, `hd44780_common_redefine_char()`, and alloc/free helpers.

Dependencies/integration: transport drivers must populate `write_cmd`, `write_data`, and optionally `write_cmd_raw4` in `struct hd44780_common`; `charlcd` core calls into these helpers via `charlcd_ops`. Risks/study notes: several timing assumptions are encoded as sleeps/delays from datasheet minima, and `gotoxy()` relies on `bwidth`/`hwidth` geometry fields that callers must configure correctly.
