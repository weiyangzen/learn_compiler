# Research: sources/bpf-next/include/uapi/linux/usb/cdc-wdm.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/cdc-wdm.h`
Single-purpose USB CDC WDM userspace ioctl definition. `IOCTL_WDM_MAX_COMMAND` reads the device’s `wMaxCommand` capability as `__u16`. It depends on `<linux/types.h>` and integrates with management/control-plane USB modem/WDM userspace. Risk is small; callers must still match the device-management functional descriptor semantics.
