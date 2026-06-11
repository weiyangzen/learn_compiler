# Research: sources/bpf-next/include/uapi/linux/vfio_ccw.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/vfio_ccw.h`
- Purpose: s390 `vfio-ccw` region layouts for channel-subsystem devices exposed through VFIO.
- Important symbols: packed regions `ccw_io_region`, `ccw_cmd_region`, `ccw_schib_region`, `ccw_crw_region`; async command bits `VFIO_CCW_ASYNC_CMD_HSCH` and `VFIO_CCW_ASYNC_CMD_CSCH`.
- Dependencies/integration: only depends on `linux/types.h`; these structs correspond to device-specific region types/subtypes referenced from `vfio.h` for CCW devices.
- Risks/study notes: all structs are `__packed`, so userspace must not assume natural alignment; comments note some regions are capability-gated, so presence must be discovered from VFIO region metadata rather than assumed.
