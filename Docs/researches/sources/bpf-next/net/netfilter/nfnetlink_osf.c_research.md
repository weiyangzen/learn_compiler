# Research: sources/bpf-next/net/netfilter/nfnetlink_osf.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nfnetlink_osf.c`
Passive OS fingerprint storage plus matching logic. Runtime helpers `nf_osf_match()` and `nf_osf_find()` parse IPv4/TCP SYN characteristics against RCU-managed `nf_osf_fingers[df]`; nfnetlink callbacks add/remove exact `nf_osf_user_finger` records after validating option layout, WSS mode, and NUL-terminated genre/version/subtype strings. Dependencies are TCP/IP header access, nf logging for optional match/unknown reporting, and `NFNL_SUBSYS_OSF`; risks/study notes: matching is strict on total option layout and window semantics, only SYN packets are considered, and duplicate fingerprint handling depends on `NLM_F_EXCL`.
