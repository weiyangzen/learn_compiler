# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_pf.h

Source group: `group-002485-4cb571f2381f`
Grouped report: `Docs/researches/groups/group-002485-4cb571f2381f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_pf.h`
- PF-facing protocol/ABI header for TLV mailbox messages and PF-specific data layouts.
- Important symbols: `enum fm10k_pf_tlv_msg_id_v1`, `enum fm10k_pf_tlv_attr_id_v1`, `struct fm10k_mac_update`, `struct fm10k_global_table_data`, `struct fm10k_swapi_error`, and the handler-construction macros such as `FM10K_PF_MSG_LPORT_MAP_HANDLER`.
- Dependencies: builds on `fm10k_type.h`, `fm10k_common.h`, and the generic TLV handler macro scheme from `fm10k_tlv.h`.
- Integration role: defines the wire-format constants shared by `fm10k_pf.c` mailbox producers/consumers and preserves alignment requirements for structures copied directly into TLV payloads.
- Risks: the packed/aligned structs are effectively ABI; field order, size, or alignment changes would break mailbox interoperability. The comments explicitly warn about 4-byte alignment.
- Study notes: the message ID space is partitioned by function (`XCAST`, MAC update, LPORT create/delete, PVID update, flow-table ops), which makes it a good index when tracing PF mailbox traffic.
