# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_trace.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_trace.c`
- Purpose: Optional debugfs relay-based trace/log port for modem log traffic.
- Important symbols: relay callbacks, `t7xx_trace_port_recv_skb()` writing raw modem log bytes into relayfs, `t7xx_port_trace_md_state_notify()` lazily creating debugfs/relay objects when the modem reaches `MD_STATE_READY`.
- Dependencies/integration: Requires `CONFIG_WWAN_DEBUGFS`, WWAN core debugfs helpers (`wwan_get_debugfs_dir()`), and a port configured with `t7xx_trace_port_ops`.
- Risks/study notes: Uses a single `t7xx_dev->debugfs_dir` slot for trace output. Buffer-full behavior is drop-on-full with a ratelimited error.
