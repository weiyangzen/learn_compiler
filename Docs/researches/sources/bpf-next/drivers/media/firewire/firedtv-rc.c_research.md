# Research: sources/bpf-next/drivers/media/firewire/firedtv-rc.c

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/firewire/firedtv-rc.c`
- Purpose: remote-control input support for FireDTV.
- Important symbols: legacy `oldtable[]`, current `keytable[]`, `fdtv_register_rc()`, `fdtv_unregister_rc()`, `fdtv_handle_rc()`.
- Dependencies: input subsystem, workqueue cancellation during unregister, `firedtv` device container.
- Integration role: converts vendor RC scan codes delivered via AV/C notifications into Linux input key events.
- Risks: code-range decoding is table-driven and rigid; unsupported codes are dropped; no repeat handling beyond discrete press/release synthesis.
- Study notes: `keytable` is copied into a writable `input_dev->keycode`, enabling user remapping semantics through input APIs.
