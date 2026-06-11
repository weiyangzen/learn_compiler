# Research: sources/bpf-next/kernel/debug/kdb/kdb_keyboard.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/debug/kdb/kdb_keyboard.c`
- Purpose: low-level i8042 keyboard polling backend for KDB on PC-style hardware.
- Important symbols: `kdb_get_kbd_char()` reads scan codes from `0x64/0x60`, tracks shift/caps/ctrl state, maps arrow/home/end/tab/delete to control characters expected by KDB, and translates via `plain_map`/`key_maps`; `kdb_kbd_cleanup_state()` swallows deferred ENTER break codes before leaving KDB.
- Dependencies/integration: depends on raw port I/O (`inb`), VT keyboard tables, KDB flags `NO_I8042`/`NO_VT_CONSOLE`, and `kdb_printf()` for unexpected state reporting.
- Risks/study notes: very hardware-specific; cleanup path spins until expected break code arrives, so it is a best-effort escape hatch for leaked ENTER events rather than a generic input layer.
