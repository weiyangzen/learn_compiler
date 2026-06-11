# Research: sources/bpf-next/include/uapi/linux/loop.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/loop.h`
- Purpose: UAPI for loop block devices and `/dev/loop-control`.
- Important symbols: `LO_FLAGS_*`, `struct loop_info`, `struct loop_info64`, `struct loop_config`, encryption type constants, `LOOP_SET_*`/`GET_*`/`CTL_*` ioctl numbers.
- Dependencies/configuration: includes legacy `__kernel_old_dev_t` and modern fixed-width types; old and 64-bit status structs are both retained for compatibility.
- Integration role: supports attaching backing files, configuring offsets/size limits/flags/block size, and atomically setting up a loop device through `LOOP_CONFIGURE`.
- Risks: mixed legacy/modern ABI. `loop_info` has obsolete encryption fields that are kept but ignored; settable vs clearable flag masks differ by ioctl path, so userspace must not assume every flag is mutable everywhere.
- Study notes: modern code should prefer `loop_info64` and `LOOP_CONFIGURE`; the older numeric ioctls remain relevant mostly for compatibility audits.
