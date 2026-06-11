# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_main.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_main.c`
This is the top-level PCI/RDMA lifecycle for EFA: device ID matching, BAR management, MSI-X setup, admin/AENQ/EQ wiring, and `ib_device` registration. Important symbols are `efa_pci_tbl`, `EFA_AENQ_ENABLED_GROUPS`, IRQ helpers, EQ creation/destruction, `efa_dev_ops`, and the staged init/remove flow split across `efa_probe_device()`, `efa_ib_device_add()`, `efa_ib_device_remove()`, and `efa_remove_device()`. It depends on the lower `efa_com_*` layer plus RDMA core and xarray lookup for completion routing; study the error unwinding carefully because probe is multi-phase and shutdown/remove paths intentionally differ.
