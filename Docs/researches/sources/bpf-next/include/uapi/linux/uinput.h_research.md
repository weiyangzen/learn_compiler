# Research: sources/bpf-next/include/uapi/linux/uinput.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/uinput.h`
UAPI for creating virtual input devices from userspace. Core elements are setup structs (`uinput_setup`, `uinput_abs_setup`, force-feedback upload/erase structs), device lifecycle ioctls (`UI_DEV_CREATE`, `UI_DEV_DESTROY`, `UI_DEV_SETUP`, `UI_ABS_SETUP`), capability bit setters (`UI_SET_*BIT`), FF request handshake ioctls, version/sysname queries, and legacy `uinput_user_dev`. It depends on `<linux/types.h>` and `<linux/input.h>` and integrates with evdev/input device emulation. Risks come from old-vs-new setup paths, FF callback protocol correctness, and kernel-version fallback behavior around `UI_DEV_SETUP`/`UI_ABS_SETUP`.
