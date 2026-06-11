# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/time-event.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/time-event.h`
- Purpose: scheduling ABI for firmware time events, remain-on-channel operations, HS2.0/AUX ROC, and session protection windows for association and P2P activity.
- Important symbols/config: `enum iwl_time_event_type`, the v1/v2 fragmentation/repetition constants, `enum iwl_time_event_policy`, `struct iwl_time_event_cmd/resp/notif`, ROC structs (`iwl_hs20_roc_req`, `iwl_roc_req_v5`, `iwl_roc_req`, `iwl_roc_notif`), and session protection structs/enums.
- Dependencies/integration: includes [`fw/api/phy-ctxt.h`] for channel description and relies on context/action enums defined elsewhere (`iwl_ctxt_action`, `id_and_color` encoding); central to association protection, P2P listen/negotiation windows, and generic off-channel scheduling.
- Risks: this file has multiple overlapping scheduling APIs with different units and encodings; v1 and v2 fragmentation/repeat semantics are not interchangeable; policy bits mix notification, placement, and presence/absence state in one field, so incorrect masking can silently change scheduling behavior.
- Study notes: keep three mental buckets: generic time events, ROC commands, and session protection; for generic TEs, parse `policy` as orthogonal subfields rather than one flat enum; comments document important firmware behavior not visible in struct shape, especially auto-removal and association-specific two-event protection.
