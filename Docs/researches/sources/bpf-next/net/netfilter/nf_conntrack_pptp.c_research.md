# Research: sources/bpf-next/net/netfilter/nf_conntrack_pptp.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_pptp.c`
- Purpose: PPTP conntrack helper module that tracks the TCP control channel, maintains PPTP session/call state, and creates GRE expectations for data channels.
- Important symbols/config: exported `nf_nat_pptp_hook`; state handlers `pptp_inbound_pkt()`, `pptp_outbound_pkt()`, `exp_gre()`, `pptp_destroy_siblings()`, `conntrack_pptp_help()`. `pptp_exp_policy` allows two GRE expectations. NAT integration is conditional through the hook and `IPS_NAT_MASK`.
- Dependencies/integration: depends on helper private data `struct nf_ct_pptp_master`, GRE conntrack/keymap support, expectation APIs, and optional NAT callback rewriting. Registered as helper `"pptp"` for IPv4/TCP port `PPTP_CONTROL_PORT`.
- Risks/study notes: file-level comments explicitly admit two limits: it assumes control flows PNS->PAC and supports only one call per session. Many “invalid” control messages only log and return `NF_ACCEPT`, so tracking errors do not actively block traffic. State updates are serialized by global `nf_pptp_lock`.
