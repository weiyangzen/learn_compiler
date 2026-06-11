# Research: sources/bpf-next/include/uapi/linux/input.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/input.h`
- Purpose: main evdev/input UAPI: event struct, ioctls, IDs, absolute axis info, keymap entries, force-feedback structures.
- Important symbols: `struct input_event`, `input_id`, `input_absinfo`, `input_keymap_entry`, `input_mask`; `EVIOC*` ioctl family; bus IDs; MT tool IDs; force-feedback structs `ff_*` and constants `FF_*`.
- Dependencies/integration: includes libc headers for userspace and `input-event-codes.h` for code namespaces. Shared by evdev devices, libevdev, X/Wayland stacks, FF applications.
- Risks: timestamp layout in `input_event` depends on word size/time64 mode; ioctl payload layouts are fixed. FF unions and effect IDs are stateful kernel-managed objects.
- Study notes: organize around three APIs: event read format, device introspection/config ioctls, and force-feedback upload/playback.
