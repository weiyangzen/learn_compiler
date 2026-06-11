# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_trace.h

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_trace.h`
- Declares tracepoints for VF mailbox send/receive and command queue descriptor send/receive, all under `TRACE_SYSTEM hns3`.
- Important symbols are `TRACE_EVENT(hclge_vf_mbx_get)`, `TRACE_EVENT(hclge_vf_mbx_send)`, and the `hclge_vf_cmd_template` event class reused by `hclge_vf_cmd_send/get`; captured fields include PCI/dev names, opcodes, and raw mailbox/descriptor payloads.
- Dependencies are Linux tracepoint machinery and mailbox/descriptor struct layouts; `hclgevf_main.c` and `hclgevf_mbx.c` call these hooks for observability.
- Risk is diagnostic exposure/perf overhead only: traces copy raw command data, which is useful for firmware debugging but can be noisy and payload-heavy.
