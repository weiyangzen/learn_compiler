# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mgmt.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mgmt.h`
- **Purpose:** Declares management-message header encoding, mgmt command enums, callback state, PF-to-mgmt runtime structures, and exported mgmt APIs.
- **Important symbols/config:** Header bitfield macros, `enum hinic_comm_cmd` values used across command queue and mailbox forwarding, and `struct hinic_pf_to_mgmt` which owns the sync lock, buffers, recv state, API-CMD chains, and callback table.
- **Dependencies/integration:** Shared by mgmt implementation, device init, mailbox forwarding, and any subsystem issuing firmware RPCs.
- **Risks/study notes:** Command values in `enum hinic_comm_cmd` are part of a firmware ABI surface. `struct hinic_recv_msg` is reused for both requests and responses, so message ownership and completion timing matter.
