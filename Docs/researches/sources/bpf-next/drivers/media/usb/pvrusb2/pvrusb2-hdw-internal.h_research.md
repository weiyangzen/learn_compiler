# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw-internal.h

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw-internal.h`
- Purpose: private driver-internal hardware state and control metadata for the `pvrusb2` USB capture path; explicitly not for public-facing V4L/sysfs layers.
- Important symbols/configuration: `struct pvr2_hdw` is the core state container; `struct pvr2_ctl_info` defines control behavior via function pointers; `struct pvr2_ctrl` binds a control definition to one hardware instance. Key constants include USB endpoints (`PVR2_VID_ENDPOINT`, `PVR2_VBI_ENDPOINT`), firmware/pathway states, `FREQTABLE_SIZE`, and lock helpers `LOCK_TAKE` / `LOCK_GIVE`.
- Dependencies: Linux USB, V4L2, I2C, workqueue, timers, cx2341x MPEG control APIs, IR I2C init data, and local device-attribute/stream headers.
- Integration role: shared backbone for `pvrusb2-hdw.c`, I2C glue, encoder management, and any module that mutates core hardware state or control state.
- Risks: `struct pvr2_hdw` is large and highly stateful, with many booleans that participate in the state machine; incorrect transitions or stale dirty flags can break streaming. Lock discipline relies on macros plus debug booleans rather than type-safe wrappers.
- Study notes: focus first on `pvr2_hdw` state bits, control dirty tracking, timers, and the split between public API in `pvrusb2-hdw.h` and private internals here.
