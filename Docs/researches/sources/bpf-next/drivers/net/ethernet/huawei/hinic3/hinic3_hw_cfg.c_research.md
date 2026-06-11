# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hw_cfg.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hw_cfg.c`
Handles capability discovery and driver-side IRQ inventory/allocation. Key functions are `hinic3_get_cap_from_fw`, the capability parsers, `hinic3_init_irq_info`, `hinic3_init_irq_alloc_info`, and the bitmap-free IRQ allocator built on `struct hinic3_irq`. It depends on mailbox mgmt commands, PCI MSI-X allocation, and hwif-reported limits; its role is to populate `hwdev->cfg_mgmt` before event queues and NIC services are created. Risks are partial-IRQ allocation semantics (`hinic3_alloc_irqs` succeeds with fewer than requested) and hard clamping of queue counts to `HINIC3_CFG_MAX_QP`; study note: this is the bridge between firmware capability structs and runtime resource counts.
