# Research: sources/bpf-next/net/ethtool/channels.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/channels.c`
Purpose: netlink GET/SET handler for RX/TX/other/combined channel counts. Important symbols: `channels_prepare_data()`, `channels_fill_reply()`, `ethnl_set_channels_validate()`, `ethnl_set_channels()`, and exported request-op table `ethnl_channels_request_ops`. Dependencies/integration: calls driver `get_channels`/`set_channels`, uses `ethtool_check_max_channel()` from `common.c`, and checks queue idleness via `netdev_queue_busy()` before shrinking active queue counts. Risks/study notes: reply omits channel classes whose `max_*` is zero, so absence means “unsupported/zero-capacity”; set-path validates maxima, guarantees at least one RX and TX path overall, and guards against shrinking below existing RSS/RXNFC/memory-provider usage.
