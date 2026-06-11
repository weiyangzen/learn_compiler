# Research: sources/bpf-next/include/scsi/fcoe_sysfs.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/fcoe_sysfs.h`
- Purpose: sysfs-side object model for exposing FCoE controller and FCF state.
- Important symbols: callback vtable `struct fcoe_sysfs_function_template`; `struct fcoe_ctlr_device` tracks controller state, queues, mode, enabled state, and LESB counters; `struct fcoe_fcf_device` stores per-FCF fabric identity, timers, state, and addressing.
- Dependencies/integration: builds on generic device/sysfs infrastructure and `fc_fcoe.h`; exported add/delete/setup functions create controller/FCF devices.
- Risks: data ownership is split between generic structs and driver-private memory (`fcoe_ctlr_device_priv`, `priv`), so lifetime discipline matters; callbacks are mostly `void`, implying state must be updated in-place before sysfs reads.
- Study notes: useful for mapping userspace-visible FCoE controller state back to internal FIP/FCoE protocol data.
