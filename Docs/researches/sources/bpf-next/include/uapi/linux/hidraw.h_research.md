# Research: sources/bpf-next/include/uapi/linux/hidraw.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hidraw.h`
Purpose: Raw HID character-device UAPI for direct descriptor and report I/O.
Important symbols: `hidraw_report_descriptor`, `hidraw_devinfo`, `HIDIOCGRDESC*`, `HIDIOCGRAW*`, `HIDIOCSFEATURE/GFEATURE`, `HIDIOCSINPUT/OUTPUT`, `HIDIOCREVOKE`, and device limits like `HIDRAW_MAX_DEVICES`.
Dependencies/integration: Depends on `linux/hid.h` for descriptor size and on `linux/types.h`; designed for unparsed access to HID devices.
Risks/study notes: Feature/input/output ioctls encode variable buffer length into ioctl numbers, so callers must size buffers precisely. `HIDIOCREVOKE` indicates explicit access invalidation support that consumers must handle.
