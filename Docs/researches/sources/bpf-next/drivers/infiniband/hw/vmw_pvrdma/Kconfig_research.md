# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/Kconfig

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/Kconfig`
Purpose: build-time enablement for the VMware paravirtual RDMA driver. It creates `CONFIG_INFINIBAND_VMWARE_PVRDMA` as a tristate.

Important configuration: depends on `NETDEVICES`, `ETHERNET`, `PCI`, `INET`, and `VMXNET3`, reflecting the driver’s pairing with VMware’s virtual NIC. The help text states the RDMA adapter relies on VMXNet3 for Ethernet capabilities.

Integration role: gates compilation of the `vmw_pvrdma` module in the enclosing RDMA hardware tree.

Risks/study notes: dependency on `VMXNET3` is substantive, not incidental; the driver later locates a paired vmxnet3 PCI function at runtime.
