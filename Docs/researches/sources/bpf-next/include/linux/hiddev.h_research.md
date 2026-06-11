# Research: sources/bpf-next/include/linux/hiddev.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hiddev.h`
- Purpose: kernel-side hiddev declarations layered on top of the userspace UAPI.
- Important symbols: `struct hiddev` state (minor, existence/open flags, waitqueue, HID pointer, list bookkeeping, initialization flag) and connect/disconnect/event/report hooks, with stubs when `CONFIG_USB_HIDDEV` is off.
- Dependencies/integration: includes `uapi/linux/hiddev.h`; integrates HID core event flow with the hiddev compatibility character device.
- Risks: feature-disabled stubs return `-1` for connect, so callers must treat hiddev as optional. State fields imply independent existence/open lifetime and linked-list concurrency via `list_lock`.
- Study notes: hiddev is legacy compared with hidraw; this header mainly shows the shape of the compatibility shim.
