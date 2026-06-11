# Research: sources/bpf-next/drivers/infiniband/hw/irdma/Kconfig

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/Kconfig`
- Purpose: Kconfig entry for the Intel `irdma` RDMA driver.
- Important configuration: `CONFIG_INFINIBAND_IRDMA` is tristate, depends on `INET`, `PCI`, and the Intel NIC drivers `IDPF`, `ICE`, and `I40E`; it selects `GENERIC_ALLOCATOR`, `AUXILIARY_BUS`, and `CRC32`.
- Integration role: this is the build-time gate that enables the `irdma` object list in the adjacent Makefile and ties the RDMA driver to supported Ethernet drivers.
- Risks: hard dependency on multiple NIC drivers means feature availability is constrained by platform/kernel configuration, not just RDMA core enablement.
- Study notes: the help text is the only visible platform support summary in this subset: IPU E2000, E810, and X722 families.
