# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mbox.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_mbox.h`
- **Purpose:** Public mailbox protocol constants, callback types, runtime state structs, and exported APIs for PF/VF mailbox messaging.
- **Important symbols/config:** Mailbox error codes, CSR mailbox offsets, function-count limits, ack types, event states, and callback state bit positions.
- **Core types:** `struct hinic_recv_mbox`, `struct hinic_send_mbox`, and `struct hinic_mbox_func_to_func` hold message reconstruction state, send write-back state, callback tables, workqueue, and VF random-ID tracking.
- **Dependencies/integration:** Shared by mailbox implementation and higher layers that register PF/VF mailbox handlers or send mailbox RPCs.
- **Risks/study notes:** The callback state arrays are raw bitfields with busy-wait unregister logic. `MAX_FUNCTION_NUM` duplicates `HINIC_MAX_FUNCTIONS`, suggesting legacy naming carried forward.
