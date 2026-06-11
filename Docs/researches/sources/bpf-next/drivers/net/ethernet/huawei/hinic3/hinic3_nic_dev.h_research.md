# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_dev.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_dev.h`
Defines the main NIC-service software state carried in `netdev_priv`, including queue arrays, RSS state, IRQ config, interrupt coalescing, MAC filter lists, work items, and feature flags. Important symbols are `struct hinic3_nic_dev`, `struct hinic3_irq_cfg`, the flag enums, and MAC filter state enum. It integrates queue management, ndo logic, IRQ handling, and rx-mode/filter work under one object. Risks are high coupling across many subsystems and lifetime sensitivity for work items and queue pointers; study note: this is the central in-memory state map for the NIC auxiliary driver.
