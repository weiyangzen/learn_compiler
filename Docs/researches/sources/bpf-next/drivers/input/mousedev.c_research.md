# Research: sources/bpf-next/drivers/input/mousedev.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mousedev.c`
- Purpose: generic userspace mouse emulation layer that converts input events into PS/2/IMPS/ExplorerPS/2 byte streams for `/dev/input/mouse*`, `/dev/input/mice`, and optional `psaux`.
- Important symbols/config: module params `xres`, `yres`, `tap_time`; event translators `mousedev_touchpad_event()`, `mousedev_abs_event()`, `mousedev_rel_event()`, queueing in `mousedev_notify_readers()`, PS/2 packet synthesis in `mousedev_packet()`, and char-device lifecycle around `mousedev_create()/destroy()`.
- Dependencies/integration/risk: depends on input handler infrastructure, cdev/miscdevice APIs, RCU, waitqueues, and fasync; integrates by attaching to broad classes of input devices and multiplexing them into per-device and combined mouse nodes; risk areas are legacy protocol emulation semantics, touchpad tap emulation heuristics, shared `mousedev_mix` state, and subtle concurrency between input event delivery and client packet buffering.
