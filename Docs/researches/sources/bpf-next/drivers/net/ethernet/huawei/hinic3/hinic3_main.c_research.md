# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_main.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_main.c`
Implements the NIC auxiliary driver probe/remove path, netdev allocation, NIC software initialization, periodic event work, feature defaults, and event handling from the common core. Important functions are `hinic3_nic_probe`, `hinic3_sw_init`, `netdev_feature_init`, `hinic3_nic_event`, and the periodic timeout reporter; dependencies include hwdev service support, NIC config/I/O helpers, RSS, ethtool/netdev ops, and auxiliary bus APIs. Its integration role is to bind the core device into a Linux netdevice. Risks include complex teardown ordering in probe failure paths, VF-specific MAC handling assumptions, and a suspicious remove sequence that frees `nic_dev` resources before resetting features using `nic_dev`; study note: compare remove/probe symmetry carefully.
