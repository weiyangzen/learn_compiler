# Research: sources/bpf-next/drivers/infiniband/hw/ionic/Kconfig

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/Kconfig`
- Purpose: build-time enablement for the AMD Pensando `ionic_rdma` driver.
- Important symbols/configuration: `CONFIG_INFINIBAND_IONIC` is a tristate depending on `NETDEVICES`, `ETHERNET`, `PCI`, `INET`, and base `IONIC`.
- Dependencies: hard dependency on the Ethernet `ionic` stack indicates this RDMA driver is not standalone.
- Integration role: exposes the module in kernel config and sets the resulting module name to `ionic_rdma`.
- Risks: none in code flow, but config dependency on the NIC driver is crucial for anyone trying to isolate the RDMA piece.
- Study notes: this tells you the driver is RoCE over a Pensando DSC NIC/LIF model, which matches the shared-header include path in the Makefile.
