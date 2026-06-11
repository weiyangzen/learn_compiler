# Research: sources/bpf-next/include/linux/uacce.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/uacce.h`
- Purpose: kernel API for UACCE accelerator devices and user queues.
- Important symbols/configuration: constants for device naming and queue regions; `struct uacce_qfile_region`, `struct uacce_ops`, `struct uacce_interface`, state enums, `struct uacce_queue`, and `struct uacce_device`. Config-gated public API: `uacce_alloc()`, `uacce_register()`, `uacce_remove()`.
- Dependencies: cdev, UAPI `misc/uacce/uacce.h`, IOMMU SVA types from included compilation context.
- Integration role: standardizes how accelerator drivers expose queue-based hardware resources to userspace with mmap/ioctl/start/stop semantics.
- Risks: queue state/lifetime crosses kernel/userspace/IOMMU domains; region arrays are fixed-size (`UACCE_MAX_REGION == 2`); disabled-config stubs return errors that drivers must handle.
- Study notes: `uacce_interface` is the minimal registration descriptor; queue methods are where device-specific policy lives.
