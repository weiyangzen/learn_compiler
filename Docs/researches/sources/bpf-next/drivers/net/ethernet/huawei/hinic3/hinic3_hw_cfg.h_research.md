# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hw_cfg.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hw_cfg.h`
Defines configuration-management data structures for IRQ bookkeeping and device capabilities. Important symbols are `struct hinic3_irq_info`, `struct hinic3_dev_cap`, `struct hinic3_nic_service_cap`, and the public init/query APIs. It integrates `hwdev` startup with NIC-service probing and queue sizing. Risks are ABI drift if firmware capability fields change without updating the derived cached representation; study note: pair with `hinic3_hw_intf.h` capability message layout.
