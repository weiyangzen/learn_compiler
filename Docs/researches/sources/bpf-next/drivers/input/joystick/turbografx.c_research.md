# Research: sources/bpf-next/drivers/input/joystick/turbografx.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/joystick/turbografx.c`
- Purpose: parport/input driver for TurboGraFX multisystem joysticks connected through a parallel-port interface.
- Important symbols: module parameters `map`, `map2`, `map3` describe port/device layout; `tgfx_timer()` polls devices; `tgfx_attach()` parses configuration and registers up to 7 `input_dev`s per parport.
- Configuration/protocol: no autodetection; the user supplies `<parport#>,<js1>...<js7>` button-count maps. Polling reads parport status/control lines and maps them into `ABS_X`, `ABS_Y`, and up to 5 buttons.
- Dependencies/integration: uses `parport`, a periodic `timer_list`, and input open/close hooks to claim/release the shared port.
- Risks: entirely configuration-driven, so bad module parameters fail late; shared port ownership and timer lifecycle matter; hardware semantics depend on status/control inversion (`^ 0x7f`, `^ 0x04`).
- Study notes: `tgfx_open()`/`tgfx_close()` show resource ownership; `tgfx_attach()` is the only place where device count and button capability are derived.
