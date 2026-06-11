# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/wmm.h

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/wmm.h`
- Purpose: small public header for mwifiex WMM, exposing bit definitions, inline helpers, and the callable queue-management API.
- Important symbols/config: `MWIFIEX_AIFSN/ACM/ACI`, `MWIFIEX_ECW_MIN/MAX`, extern `tos_to_tid_inv`, inline `mwifiex_get_tid()` and `mwifiex_wmm_is_ra_list_empty()`, plus prototypes for enqueueing, init, downgrade, status parsing, and RA-list updates.
- Dependencies/integration/risk/study: depends on mwifiex-private structs, skb/list primitives, and IEEE WMM element types defined elsewhere. It is the contract surface between WMM logic and the rest of mwifiex. `mwifiex_get_tid()` assumes the head skb priority is authoritative for the whole RA list, so queue homogeneity is an implicit invariant worth checking when tracing bugs.
