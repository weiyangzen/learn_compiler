# Research: sources/bpf-next/tools/perf/trace/beauty/usbdevfs_ioctl.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/usbdevfs_ioctl.sh`
Parses `usbdevice_fs.h` to generate the main `USBDEVFS_*` ioctl table and emits a disabled `#if 0` secondary table for `*32` compat variants. The regex is more complex than most because it must handle plain `_IO*` and `_IOC(...)`-style wrappers like `USBDEVFS_CONNINFO_EX(len)`.
