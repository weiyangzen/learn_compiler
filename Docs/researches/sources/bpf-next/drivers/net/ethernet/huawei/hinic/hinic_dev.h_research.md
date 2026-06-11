# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_dev.h

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_dev.h`
- Central software state definition for the HiNIC netdev driver.
- Important symbols are `struct hinic_dev`, `enum hinic_flags`, RSS/coalesce/debug helper structs, and `struct hinic_devlink_priv`; `hinic_dev` ties together netdev, hardware device, queue arrays, workqueue state, RSS config, SR-IOV info, debugfs nodes, and user-visible cable/module flags.
- Dependencies span most of the driver (`hinic_hw_dev.h`, TX/RX, SR-IOV, devlink); this is the cross-subsystem context object passed through ethtool, debugfs, and control paths.
- Risks are the usual shared-state ones: many features mutate `flags`, queue counts, and user-configurable RSS/coalesce arrays, so restart/open-close ordering matters.
