# Research: sources/bpf-next/drivers/input/misc/uinput.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/uinput.c`
Character-device implementation of userspace-created input devices (`/dev/uinput`), including event injection, device setup, FF upload/erase request round-tripping, compat ioctls, and timestamp validation. Central structures are `struct uinput_device` and `struct uinput_request`; major flows include `uinput_create_device()`, request queueing via `uinput_request_submit()`, `uinput_write()` for legacy setup vs live event injection, and the large ioctl dispatcher handling `UI_*`. Dependencies are the core input subsystem, miscdevice registration, userspace ABI from `uapi/linux/uinput.h`, MT helpers, and compat translation. Integration role is foundational ABI glue rather than hardware support; risk areas include state-machine transitions (`UIST_*`), request-slot lifetime under teardown, and the small ring buffer used for events from kernel back to userspace.
