# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_pptp.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_pptp.h`
- Purpose: private conntrack/NAT definitions for PPTP control-plane parsing plus GRE call-ID tracking.
- Key symbols: `pptp_ctrlsess_state`, `pptp_ctrlcall_state`, `nf_ct_pptp_master`, `nf_nat_pptp`, full PPTP control message structs, `union pptp_ctrl_union`, `nf_nat_pptp_hook`.
- Dependencies/integration: ties conntrack state to GRE via `nf_ct_gre_keymap *keymap[IP_CT_DIR_MAX]`; NAT helpers patch control packets through outbound/inbound hook callbacks and expectation helpers.
- Risks/study notes: layout and endianness matter (`__be16/__be32` mixed with host-order fields); message coverage is fixed by `PPTP_MSG_MAX`; this header is protocol ABI for in-kernel helpers, not uapi.
