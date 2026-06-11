# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-sysfs.c

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-sysfs.c`
- Purpose: builds sysfs representation for device identity and every control, with optional debug interface.
- Important symbols/configuration: `struct pvr2_sysfs`, per-control `struct pvr2_sysfs_ctl_item`, attribute show/store handlers, `class_dev_create/destroy`, `pvr2_sysfs_add_controls`, global class `pvr2_class`.
- Dependencies: control API (`pvr2_ctrl_*`), hardware API, context/channel infrastructure, sysfs/device core, optional debug interface under `CONFIG_VIDEO_PVRUSB2_DEBUGIFC`.
- Integration role: exposes runtime control metadata and values to userspace outside V4L2 proper, and ties sysfs lifecycle to the driver context/channel model.
- Risks: dynamically creates many attributes/groups; partial creation failures leave a best-effort interface rather than aborting wholesale. Writes commit controls immediately via `pvr2_hdw_commit_ctl`, so sysfs writes participate directly in the hardware state machine.
- Study notes: `store_val_any` is the central write path. The per-control group naming scheme is `ctl_<control-name>`.
