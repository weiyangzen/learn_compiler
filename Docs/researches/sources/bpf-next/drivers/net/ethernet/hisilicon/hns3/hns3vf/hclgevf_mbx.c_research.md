# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_mbx.c

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_mbx.c`
- Implements VF mailbox transport and dispatch: sends VF->PF mailbox commands, waits for synchronous responses, drains CRQ entries from hardware, and queues async PF->VF notifications into the VF ARQ ring.
- Important symbols are `hclgevf_send_mbx_msg()`, `hclgevf_get_mbx_resp()`, `hclgevf_handle_mbx_response()`, `hclgevf_mbx_handler()`, and `hclgevf_mbx_async_handler()`; supported async opcodes here are link status/mode, reset assertion, pushed VLAN info, and promisc info.
- Dependencies include mailbox descriptor layouts from `hclge_mbx.h`, command send path from `hclgevf_cmd_send()`, tracepoints from `hclgevf_trace.h`, and reset/link/VLAN helpers in `hclgevf_main.c`; this is the VF control-plane bridge to PF firmware.
- Risks are timeout and matching correctness: sync responses are polled with sleeps, `match_id` is optional depending on PF support, and mailbox operation hard-fails when `CMD_DISABLE` is set during reset; async ARQ overflow drops messages.
- Study note: the split between “fast-path response handling in interrupt/CRQ context” and “slow-path async processing in service task context” is the main design choice.
