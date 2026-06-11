# Research: sources/bpf-next/drivers/vdpa/Makefile

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/Makefile`
Build dispatcher for the vDPA subtree: `obj-$(CONFIG_VDPA) += vdpa.o` plus per-driver subdirectories keyed by the Kconfig symbols. Its integration role is purely composition, but it shows the driver partitioning: simulators, userspace, Intel/Alibaba/SolidRun/Pensando/Marvell PCI drivers, and the mlx5 auxiliary-based stack.
