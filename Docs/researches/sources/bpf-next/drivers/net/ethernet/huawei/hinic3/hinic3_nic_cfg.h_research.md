# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_cfg.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_cfg.h`
Declares NIC configuration APIs, NIC event enums, queue CI attributes, link-mode/port-info structs, pause config, and a small NIC config cache struct. Important symbols are `enum hinic3_nic_event_type`, `struct hinic3_sq_attr`, `struct hinic3_nic_port_info`, and the many exported setters/getters used by netdev/ethtool/filter code. It integrates NIC-service control paths with the rest of the driver. Study note: this header ties together user-facing behavior and firmware-facing `hinic3_mgmt_interface.h` payloads.
