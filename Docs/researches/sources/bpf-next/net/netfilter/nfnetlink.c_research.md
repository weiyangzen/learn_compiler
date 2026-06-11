# Research: sources/bpf-next/net/netfilter/nfnetlink.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nfnetlink.c`
Generic nfnetlink transport, dispatch, and batch engine. It maintains per-subsystem registration in `table[]`, exposes send/unicast/broadcast helpers, parses attributes with subsystem policies in `nfnetlink_rcv_msg()`, and implements transactional batching in `nfnetlink_rcv_batch()` with replay, commit, abort, and deferred ACK/error delivery. Dependencies are per-net netlink sockets, RCU plus per-subsystem mutexes, module autoload, and subsystem-provided `commit/abort/valid_genid`; risks/study notes: replay on `-EAGAIN` is central, `NFNL_MAX_ATTR_COUNT` is a hard safety bound, and batch error handling intentionally accumulates multiple failures before replying.
