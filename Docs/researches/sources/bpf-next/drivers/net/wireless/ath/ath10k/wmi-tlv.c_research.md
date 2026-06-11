# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi-tlv.c

Source group: `group-002726-7ed5ac8dc1cf`
Grouped report: `Docs/researches/groups/group-002726-7ed5ac8dc1cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi-tlv.c`
- Purpose: TLV-format implementation of the WMI backend. It parses TLV firmware events, generates TLV-encoded command skbs, defines TLV command/parameter maps, and attaches them to `ar->wmi`.
- Important symbols and structure: `wmi_tlv_policies` plus `ath10k_wmi_tlv_iter()`/`ath10k_wmi_tlv_parse_alloc()` form the generic TLV parser with minimum-length validation; `ath10k_wmi_tlv_op_rx()` is the event dispatcher; `WMI_TLV_ABI_VER*` constants enforce firmware ABI compatibility in service-ready parsing; `wmi_tlv_cmd_map`, `{pdev,peer,vdev}_param_map`, `wmi_tlv_ops`, and `ath10k_wmi_tlv_attach()` bind the backend into the generic layer.
- Dependencies/integration: heavily depends on shared ath10k helpers from `core`, `mac`, `wmi`, `wmi-ops`, `wmi-tlv`, `p2p`, `testmode`, and `txrx`, plus mac80211/cfg80211 and kernel tracing. This file is the format-specific half of the interface declared in `wmi-ops.h`.
- ABI/binary-tooling relevance: almost every `gen_*` function writes explicit TLV tags, lengths, padding/roundup rules, and little-endian fields, so this file is the wire-format reference for TLV firmware. Nested TLV arrays are common in init, scan, peer-assoc, PNO, WoW, and TDLS commands.
- Risks: many parsers trust firmware-provided counts/length relationships after only local checks, especially stats and nested-array paths; several ops are intentionally unimplemented in `wmi_tlv_ops` (`gen_mgmt_tx`, ADDBA/DELBA, GPIO), so callers must tolerate `-EOPNOTSUPP`; `ath10k_wmi_tlv_op_gen_wow_add_pattern()` allocates a rate-limit TLV but does not visibly initialize its `u32` payload; `ath10k_wmi_tlv_op_gen_p2p_go_bcn_ie()` trusts `p2p_ie[1]` without a visible caller-side length guard.
- Study notes: best reading order is parser infrastructure, event dispatcher, selected pull helpers, selected `gen_*` builders, then the mapping tables and final attach function. The file is long, but most functions follow one repeated pattern: validate inputs, allocate skb, emit TLV header(s), fill payload, and rely on `wmi-ops.h` wrappers for sending.
