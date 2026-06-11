# Research: sources/bpf-next/drivers/input/keyboard/lkkbd.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/lkkbd.c`
- Purpose: serio/RS232 driver for DEC LK201/LK401 keyboards, including LED, bell, and keyclick control.
- Important symbols/config: massive `lkkbd_keycode[]`; module params for bell/keyclick volumes and `lk201_compose_is_alt`; detection state via `ignore_bytes` and `id[]`; reinit work `lkkbd_reinit()` sends protocol commands (`REQUEST_ID`, `SET_DEFAULTS`, `ENABLE_LK401`, mode setup).
- Dependencies/integration: attaches as a `serio_driver` with protocol `SERIO_LKKBD`; exposes `EV_KEY`, `EV_LED`, `EV_SND`, `EV_REP`; uses `serio_write()` command channel and async reconnect/reset handling.
- Risks/study notes: key press/release for ordinary scancodes is inferred by toggling current input state, not explicit up/down bytes, so missed events can invert state; connect/disconnect path manually manages `input_get/put_device()` around unregister, worth checking for lifetime assumptions.
