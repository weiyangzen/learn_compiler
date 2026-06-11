# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_net.c

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_net.c`
- Purpose: higher-level control-plane protocol layer on top of the mailbox, used for link/MTU/MAC/offload/statistics requests and firmware notifications.
- Important symbols: `OCTEP_CP_VERSION_CURRENT`, `octep_ctrl_net_*` request helpers, `init_send_req()`, `octep_send_mbox_req()`, `process_mbox_resp()`, and `octep_ctrl_net_recv_fw_messages()`.
- Dependencies/integration: depends on `octep_ctrl_mbox`, `octep_ctrl_net.h`, `octep_pfvf_mbox.h`, wait queues, and a per-device pending-request list keyed by mailbox `msg_id`.
- Risks: response matching is list-linear and unsynchronized in this file, so correctness depends on caller-side serialization or external locking around `ctrl_req_wait_list`; `wait_event_interruptible_timeout()` treats `ret == 1` as failure, which is conservative but slightly odd because positive returns indicate success with remaining jiffies.
- Study notes: command availability is version-gated against firmware min/max supported protocol; unsolicited firmware notifications are either reflected into netdev carrier state or forwarded to PF/VF mailbox notification handling.
