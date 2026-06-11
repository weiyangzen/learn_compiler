# Research: sources/bpf-next/drivers/input/joydev.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/joydev.c`
- Purpose: implements `/dev/input/js*` legacy joystick interface on top of the input core.
- Important symbols: `struct joydev`, `struct joydev_client`, correction logic `joydev_correct()`, event fanout `joydev_event()`, legacy read path `joydev_0x_read()`, ioctl handlers for calibration/maps, blacklist and absolute-mouse filters, `joydev_connect()/disconnect()`.
- Dependencies: input core handler model, char-device plumbing, joystick UAPI structs/ioctls, compat ioctl handling, per-client ring buffers and async notification.
- Integration role: attaches to joystick-like input devices, remaps ABS/BTN capabilities into joystick numbering, exposes startup state and event stream through `js_event`.
- Risks/study notes: device matching deliberately excludes touch devices, accelerometers on composite gamepads, and absolute mice; startup events are synthesized per client; two ABIs coexist (`struct js_event` stream and old `JS_DATA_TYPE` read).
