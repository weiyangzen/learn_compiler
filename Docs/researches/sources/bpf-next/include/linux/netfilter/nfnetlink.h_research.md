# Research: sources/bpf-next/include/linux/netfilter/nfnetlink.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nfnetlink.h`
- Purpose: kernel-side nfnetlink subsystem registration and message helper API.
- Key symbols: `nfnl_info`, `nfnl_callback`, `nfnetlink_subsystem`, send/unicast/broadcast helpers, `nfnl_msg_type()`, `nfnl_msg_put()`, subsystem locking APIs.
- Dependencies/integration: sits on top of generic netlink/netlink headers and organizes per-subsystem callback tables with mutex/RCU/batch semantics.
- Risks/study notes: callback `type` controls locking model; commit/abort hooks imply transactional batching; lockdep helper is a stub outside `CONFIG_PROVE_LOCKING`.
