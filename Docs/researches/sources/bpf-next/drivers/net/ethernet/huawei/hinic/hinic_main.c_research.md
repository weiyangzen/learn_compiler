# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_main.c

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_main.c`
- Purpose: top-level netdev/PCI driver entry point for legacy HiNIC, covering probe/remove, interface open/close, queue object creation, feature toggles, RSS setup, link-event callbacks, and netdevice ops registration.
- Important symbols: module params `tx_weight`/`rx_weight`, PCI IDs, `hinic_open`, `hinic_close`, `create_txqs/rxqs`, `hinic_enable_rss`, `set_features`, `nic_dev_init`, `hinic_probe/remove`, and the PF/VF-specific `net_device_ops` tables.
- Dependencies: ties together almost every subsystem visible here: hardware device init, port management, TX/RX queue wrappers, debugfs, devlink, SR-IOV, RSS, and firmware callbacks. Uses `mgmt_lock` semaphore to serialize management operations and state changes.
- Integration role: orchestrates lifecycle. `hinic_hwdev_ifup()` allocates hardware queue resources, `create_txqs/rxqs()` build logical wrappers, feature programming pushes configuration to firmware, and link events update carrier and VF notifications.
- Risks: cleanup paths are long and order-sensitive; correct unwinding depends on flags like `HINIC_INTF_UP` and `HINIC_RSS_ENABLE`. `change_mac_addr` iterates VLAN bitmap and stops on first failure, so partial programming across VLANs is possible. RSS enablement degrades to single-queue mode on template allocation failure.
- Study notes: read `hinic_open` and `nic_dev_init` first for lifecycle, then `set_features` for runtime configuration policy. Feature failure handling mutates `netdev->features` directly on partial errors.
