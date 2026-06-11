# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_cfg.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_cfg.c`
Implements NIC-service firmware RPCs: feature negotiation, function table/MTU, LRO, VLAN offload/filtering, MAC CRUD, CI table programming, queue flush, RX mode, port/vport state, DCB, link state/info, and pause config. Important functions are `hinic3_feature_nego`, `hinic3_set_function_table`, `hinic3_set_mac`/`del_mac`/`update_mac`, `hinic3_set_rx_mode`, and `hinic3_get_port_info`; dependencies are mailbox transport plus ABI structs from `hinic3_mgmt_interface.h`. It is the control-plane adapter used by ethtool, ndo paths, RSS/NIC I/O setup, and filter logic. Risks include firmware-status interpretation subtleties for VF MAC ownership, reliance on mgmt status magic values, and some typo-prone status constants; study note: this file is where most user-visible netdevice changes become firmware commands.
