# Research: sources/bpf-next/drivers/infiniband/hw/qedr/Kconfig

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/Kconfig`
- **Purpose:** Build-time enablement for the QLogic `qedr` RDMA driver.
- **Important symbols/configuration:** `CONFIG_INFINIBAND_QEDR` is a `tristate`, gated by `64BIT`, `QEDE`, and `PCI`, and selects `QED_LL2`, `QED_OOO`, and `QED_RDMA`.
- **Dependencies / integration / risks / study notes:** Shows `qedr` is tightly coupled to the QED/QEDE stack and only supported on 64-bit builds; selected symbols imply dependence on LL2 transport, out-of-order support, and the QED RDMA core.
