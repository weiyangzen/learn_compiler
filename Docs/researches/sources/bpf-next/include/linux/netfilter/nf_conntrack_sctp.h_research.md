# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_sctp.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_sctp.h`
- Purpose: per-connection SCTP state tracked by conntrack.
- Key symbols: `ip_ct_sctp` with `state`, per-direction `vtag[]`, `init[]`, `last_dir`, `flags`.
- Dependencies/integration: imports `enum sctp_conntrack` from uapi and uses `IP_CT_DIR_MAX` direction indexing.
- Risks/study notes: verification tag handling is central; incorrect direction bookkeeping would break association tracking and multihoming-related logic.
