# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_dev.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_dev.h`
- **Purpose:** Declares the main device object model, firmware command payload structs, command enums, fault-report schemas, and exported device-level APIs.
- **Important symbols/config:** `HINIC_MAX_QPS`, large `enum hinic_port_cmd`, `enum hinic_comm_cmd` consumers, reset/resource state enums, and ABI structs like `hinic_cmd_hw_ioctxt`, `hinic_msix_config`, `hinic_comm_board_info`, and fault/watchdog records.
- **Core types:** `struct hinic_hwdev` is the shared device root; `struct hinic_pfhwdev` extends it with PF-to-mgmt channel, NIC event callback table, and self-command dispatch info.
- **Dependencies:** Pulls in HWIF/EQ/QP/IO/mailbox headers and Linux devlink types.
- **Integration role:** This header is the control-plane schema hub used by init code, IO code, mailbox forwarding, and devlink health reporters.
- **Risks/study notes:** Many structs are clearly firmware message ABI and must stay layout-stable. The command enums are sparse and reused across mgmt/mailbox paths, so mismatches are hard to debug.
