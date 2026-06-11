# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_sip.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_sip.h`
- Purpose: shared SIP/SDP conntrack helper declarations plus NAT rewrite hook surface.
- Key symbols: `nf_ct_sip_master`, expectation classes, `sdp_media_type`, `sip_handler`, `sip_header`, header enums, `nf_nat_sip_hooks`, `ct_sip_*` parsers.
- Dependencies/integration: SIP helper parses requests/headers/SDP and hands NAT-sensitive edits to `nf_nat_sip_hooks`; media expectations feed RTP/RTCP conntrack expectations.
- Risks/study notes: parser APIs expose offsets/lengths into packet payloads, so bounds correctness is critical; typo-like parameter `matchen` in `ct_sip_parse_numerical_param()` is part of the declared interface here.
