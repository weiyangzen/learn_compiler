# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_sysfs.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_sysfs.h`
Purpose: prototypes and exported attribute group for the sysfs layer. Important symbols: register/unregister PF sysfs, add/remove per-QPN nodes, `usnic_attr_group`. Dependencies/integration: used by module mainline and QP-group code. Risks/study notes: interface is straightforward; implementation details live entirely in `usnic_ib_sysfs.c`.
