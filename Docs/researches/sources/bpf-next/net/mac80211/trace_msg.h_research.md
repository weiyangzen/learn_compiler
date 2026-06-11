# Research: sources/bpf-next/net/mac80211/trace_msg.h

Source group: `group-004096-0a8cff121c31`
Grouped report: `Docs/researches/groups/group-004096-0a8cff121c31_research.md`

## `sources/bpf-next/net/mac80211/trace_msg.h`
- Purpose: Separate tracepoint schema for formatted message tracing, used only when `CONFIG_MAC80211_MESSAGE_TRACING` is enabled.
- Important symbols/configuration: `TRACE_SYSTEM` is `mac80211_msg`. `DECLARE_EVENT_CLASS(mac80211_msg_event, ...)` stores a formatted string using `__vstring`/`__assign_vstr`, and concrete events are `mac80211_info`, `mac80211_dbg`, and `mac80211_err`.
- Dependencies: `linux/tracepoint.h`, `net/mac80211.h`, and internal `ieee80211_i.h`; instantiated via inclusion from `trace.c`.
- Integration role: Complements the structured tracepoints in `trace.h` by capturing free-form human-readable debug/info/error messages as trace events.
- Risks: Because payload is formatted text rather than structured fields, downstream tooling gets less schema stability and more string-parsing burden. Compile-time gating means this channel may be absent in many builds.
- Study notes: This file is small but important for observability: it shows the exact bridge between printk-style diagnostics and trace buffers, with formatting performed at trace emission time from a live `va_format`.
