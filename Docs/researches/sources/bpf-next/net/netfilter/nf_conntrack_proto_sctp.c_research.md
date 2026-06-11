# Research: sources/bpf-next/net/netfilter/nf_conntrack_proto_sctp.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_sctp.c`
- Purpose: full SCTP connection-state tracker with chunk-level validation, verification-tag handling, timeout management, and netlink export/import.
- Important symbols/config: state tables `sctp_conntracks`, chunk walker `for_each_sctp_chunk`, validators `do_basic_checks()` and `sctp_error()`, transition logic `sctp_new_state()`, main handler `nf_conntrack_sctp_packet()`, early-drop check `sctp_can_early_drop()`.
- Dependencies/integration: depends on SCTP chunk parsing, per-conn spinlock state, per-net timeout arrays, event cache notifications, and optional netlink/procfs support.
- Risks/study notes: comments list unresolved protocol coverage gaps, including reply-direction INIT handling and incomplete multihoming support. Heartbeat/vtag recovery logic is subtle and stateful. This is one of the denser protocol trackers; studying chunk ordering and vtag rules is more important than the timeout plumbing.
