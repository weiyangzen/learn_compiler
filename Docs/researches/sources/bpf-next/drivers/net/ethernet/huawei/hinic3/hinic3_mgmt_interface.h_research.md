# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_mgmt_interface.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_mgmt_interface.h`
Defines the L2NIC/HILINK management ABI used by NIC configuration code: feature negotiation, function table, MAC/VLAN, CI table, pause/LRO/RSS/DCB commands, RX mode bits, and port/link command payloads. Important symbols are `enum l2nic_cmd`, `enum hinic3_nic_feature_cap`, RSS type macros, `struct mag_cmd_get_port_info`, and many command structs. It is the firmware contract consumed by `hinic3_nic_cfg.c` and surfaced indirectly to ethtool and netdev ops. Risks are ABI compatibility and sparse validation of returned fields; study note: this is the NIC-service-specific counterpart to `hinic3_hw_intf.h`.
