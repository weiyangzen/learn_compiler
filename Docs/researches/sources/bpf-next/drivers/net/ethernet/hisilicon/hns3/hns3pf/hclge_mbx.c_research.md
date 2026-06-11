# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mbx.c

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mbx.c`
Purpose: PF mailbox control plane for VF-originated requests and PF-to-VF notifications, including MAC/VLAN management, queue/vector mapping, keepalive, MTU, RSS key reads, reset signaling, and link/VLAN status pushes.

Important symbols/configuration: `hclge_gen_resp_to_vf`, `hclge_send_mbx_msg`, `hclge_mbx_handler`, the opcode dispatch table `hclge_mbx_ops_list`, request/response helpers for ring-vector mapping, and notification helpers like `hclge_push_vf_link_status` and `hclge_push_vf_port_base_vlan_info`.

Dependencies: `hclge_main.h` for device/vport state and exported helpers, `hclge_mbx.h` for mailbox wire structs/opcodes, `hclge_comm_rss.h` for RSS storage, command-queue send path via `hclge_cmd_send`, and tracing via `hclge_trace.h`.

Integration role: this is the PF-side RPC server for VFs. It translates mailbox payloads into local driver operations, often by marking vport state and scheduling `service_task` rather than doing all work inline. It also acts as PF’s async notifier for reset, link, and VLAN state.

Risks: request validation is partial and opcode-specific. Ring-chain parsing validates `tqp_index` bounds but relies on mailbox format correctness. `hclge_mbx_request_handling` indexes `hclge_mbx_ops_list` directly with `req->msg.code`; safety depends on the command producer keeping codes within `HCLGE_MBX_OPCODE_MAX`. Some handlers mutate shared MAC/VLAN state and defer execution, so ordering with reset/service work matters.

Study notes: the cleanest path to understand behavior is `hclge_mbx_handler` -> `hclge_mbx_request_handling` -> handler. Watch the distinction between synchronous replies (`hclge_gen_resp_to_vf`) and one-way push messages (`hclge_send_mbx_msg`). `need_notify` and `HCLGE_VPORT_STATE_*` bits connect mailbox traffic to later service processing.
