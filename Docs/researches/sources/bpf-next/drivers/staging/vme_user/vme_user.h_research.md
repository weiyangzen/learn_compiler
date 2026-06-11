# Research: sources/bpf-next/drivers/staging/vme_user/vme_user.h

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/staging/vme_user/vme_user.h`
- User/kernel ABI header for the `vme_user` character driver.
- Important symbols/config: `struct vme_master`, `struct vme_slave`, `struct vme_irq_id`, `VME_IOC_MAGIC`, ioctl numbers `VME_GET_SLAVE`, `VME_SET_SLAVE`, `VME_GET_MASTER`, `VME_SET_MASTER`, `VME_IRQ_GEN`, and `VME_USER_BUS_MAX`.
- Dependencies/integration: shared by `vme_user.c`; the fixed-width `__packed` structs are the ABI surface userspace must match exactly. Risks/study notes: the ABI directly exposes low-level bus attributes (`aspace`, `cycle`, `dwidth`) and has no versioning layer, so compatibility changes are expensive.
