# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hw_intf.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hw_intf.h`
Defines the mailbox/mgmt ABI: message header structs, module IDs, command enums, firmware command payload layouts, and service identifiers. Important symbols include `struct mgmt_msg_head`, `struct mgmt_msg_params`, `enum mgmt_mod_type`, `enum comm_cmd`, `struct cfg_cmd_dev_cap`, and many command payload structs. It is the binary contract shared by `hw_comm`, `hw_cfg`, `mbox`, `mgmt`, and NIC config code. Risks are strict layout/endianness compatibility and sparse validation of returned payload contents; study note: this file is the firmware-facing ABI reference for the entire subset.
