# Research: sources/bpf-next/drivers/input/serio/serio_raw.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/serio/serio_raw.c`
- Purpose: exposes a raw byte-stream view of selected serio ports to userspace via `miscdevice`, emulating old `/dev/psaux`-style access.
- Important symbols/config: `struct serio_raw` holds a 64-byte ring buffer, client list, waitqueue, kref, and `dead` flag; `struct serio_raw_client` tracks per-open async notification state; `serio_raw_serio_ids` matches `SERIO_8042` / `SERIO_8042_XL`; driver is `manual_bind = true`.
- Dependencies/integration: plugs into the serio core as a `serio_driver`; uses `serio_open/close`, `serio_write`, `serio_get/set_drvdata`; surfaces device nodes through `misc_register`, preferring `PSMOUSE_MINOR` then falling back to dynamic minor.
- Risks/study notes: interrupt path drops bytes silently on queue-full by refusing to advance head when it would collide with tail; reads/writes mix `serio_pause_rx` and a global mutex for synchronization; disconnect sets `dead` and wakes sleepers, so userspace must handle `-ENODEV`/`EPOLLHUP`.
