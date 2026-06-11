# Research: sources/bpf-next/net/mac80211/trace.c

Source group: `group-004096-0a8cff121c31`
Grouped report: `Docs/researches/groups/group-004096-0a8cff121c31_research.md`

## `sources/bpf-next/net/mac80211/trace.c`
- Purpose: Compilation unit that instantiates mac80211 tracepoints and, when enabled, bridges formatted log messages into both printk-style output and trace events.
- Important symbols: `CREATE_TRACE_POINTS` before including `trace.h` emits the tracepoint definitions. Under `CONFIG_MAC80211_MESSAGE_TRACING`, helpers `__sdata_info()`, `__sdata_dbg()`, `__sdata_err()`, and `__wiphy_dbg()` build `struct va_format` objects and feed `trace_mac80211_*` events.
- Dependencies: `linux/module.h`, `net/cfg80211.h`, local `driver-ops.h`, `debug.h`, `trace.h`, and `trace_msg.h`.
- Integration role: Central glue point for the `TRACE_EVENT` declarations in the headers; also provides runtime message tracing hooks used alongside normal kernel logging.
- Risks: Varargs formatting paths must preserve `va_list` lifetime exactly across printk/trace use. Behavior is compile-time gated, so observability differs materially with `CONFIG_MAC80211_MESSAGE_TRACING`.
- Study notes: `trace.c` itself is thin; most semantics live in the trace headers. Its main importance is that it turns those macro declarations into actual tracepoint objects and optional log-to-trace adapters.
