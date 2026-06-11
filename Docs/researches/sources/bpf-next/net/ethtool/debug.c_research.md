# Research: sources/bpf-next/net/ethtool/debug.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/debug.c`
Purpose: netlink GET/SET handler for driver debug message levels (`msglevel`). Important symbols: `debug_prepare_data()`, `debug_reply_size()`, `debug_fill_reply()`, `ethnl_set_debug()`, and `ethnl_debug_request_ops`. Dependencies/integration: uses the shared bitset helpers with `netif_msg_class_names`, and driver `get_msglevel`/`set_msglevel` ethtool ops. Risks/study notes: compact-vs-verbose bitset output is driven by request flags; updates are all-or-mask based through the generic bitset parser, so driver-specific message-class semantics remain outside this layer.
