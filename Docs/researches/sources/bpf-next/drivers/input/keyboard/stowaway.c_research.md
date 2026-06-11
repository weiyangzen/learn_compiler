# Research: sources/bpf-next/drivers/input/keyboard/stowaway.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/stowaway.c`
Very small serio driver for the Stowaway RS232 keyboard. It is essentially a static 128-entry scancode table, an interrupt callback that reports press/release when the table entry is nonzero, and connect/disconnect glue around `serio_open()` and input registration. Integration is through `SERIO_RS232` + `SERIO_STOWAWAY`; the visible protocol layer is minimal and silently ignores unmapped codes.
