# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hclge_mbx.h

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hclge_mbx.h`
Defines the HNS3 mailbox protocol ABI between VF/PF and M7/PF: opcodes, subcodes, packed message layouts, response bookkeeping, ring/arq limits, and helper structs for link/VLAN/queue/MTU payloads. Important symbols are `enum HCLGE_MBX_OPCODE`, the VLAN/mac-vlan subcode enums, `struct hclge_mbx_{vf_to_pf,pf_to_vf}_cmd`, `struct hclgevf_mbx_resp_status`, and the packed payload structs like `hclge_mbx_link_status` and `hclge_mbx_vf_queue_info`. Dependencies are low-level kernel integer/types/mutex facilities plus forward declarations for PF/VF device types; this header is protocol-facing rather than implementation-facing. Main risks/study points: message sizes are tightly fixed (`HCLGE_MBX_MAX_*`), packing/endianness matter for on-wire firmware interoperability, and opcode namespace mixes synchronous control with async notifications, so consumers must match `match_id` and payload interpretation carefully.
