# Research: sources/bpf-next/include/uapi/linux/hiddev.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hiddev.h`
Purpose: Older structured HID userspace API for parsing reports/usages/collections via ioctls.
Important symbols: structs `hiddev_event`, `hiddev_devinfo`, `hiddev_report_info`, `hiddev_field_info`, `hiddev_usage_ref`, `hiddev_usage_ref_multi`, report/field constants, and `HIDIOC*` ioctls.
Dependencies/integration: Includes `<linux/types.h>` only; sits above raw HID and exposes parsed report-descriptor concepts.
Risks/study notes: This API is very stateful: comments describe multi-step `GUSAGE/SUSAGE/SREPORT` sequences and report traversal. Large fixed arrays (`HID_MAX_MULTI_USAGES`) make structure size notable for ABI and stack usage.
