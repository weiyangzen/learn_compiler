# Research: sources/bpf-next/drivers/infiniband/hw/hns/Makefile

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/Makefile`
Purpose: builds the HNS RoCE driver objects into `hns-roce-hw-v2.o`.

Important symbols/configuration: adds include paths into HNS3 Ethernet directories and local source; object list spans core bring-up, command, PD/AH/MR/QP/CQ/SRQ, alloc/db, restrack, debugfs, hardware-v2, and bonding.

Dependencies: hard compile-time coupling to `drivers/net/ethernet/hisilicon/hns3`, `hns3pf`, and `hns3_common`.

Integration role: maps `CONFIG_INFINIBAND_HNS_HIP08` to the final module and shows the driver is split into transport resources plus hardware-specific and bonding layers.

Risks/study notes: the include-path coupling means network-driver internal header changes can break RDMA builds.
