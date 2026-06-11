# Research: sources/bpf-next/include/net/tc_act/tc_tunnel_key.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_tunnel_key.h`
Purpose: tc action state for setting/releasing tunnel metadata on packets. Important symbols: `tcf_tunnel_key_params`, `tcft_action`, `tcft_enc_metadata`, predicates `is_tcf_tunnel_set()/release()`, `tcf_tunnel_info()`, and `tcf_tunnel_info_copy()`. Dependencies/integration: depends on tc action core, UAPI tunnel-key defs, and `metadata_dst`/`ip_tunnel_info`. Risks/study notes: helpers require `a->tcfa_lock` for protected dereference, and `tcf_tunnel_info_copy()` allocates/copies variable-length options, so option-size handling is a key follow-up.
