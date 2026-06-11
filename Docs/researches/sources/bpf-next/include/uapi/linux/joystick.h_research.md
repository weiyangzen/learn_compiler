# Research: sources/bpf-next/include/uapi/linux/joystick.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/joystick.h`
Purpose: classic `/dev/js` joystick ABI for events, calibration, and mapping ioctls. Important symbols: `JS_VERSION`, event flags `JS_EVENT_*`, `struct js_event`, correction structs, ioctl set `JSIOCG*`/`JSIOCS*`, and legacy v0.x compatibility structs. Dependencies/integration: depends on `<linux/input.h>` for axis/button counts and key codes; used by old joystick userspace distinct from evdev. Risks/study notes: two eras of ABI coexist; modern apps generally prefer evdev, but compatibility users still depend on the old correction/mapping interfaces.
