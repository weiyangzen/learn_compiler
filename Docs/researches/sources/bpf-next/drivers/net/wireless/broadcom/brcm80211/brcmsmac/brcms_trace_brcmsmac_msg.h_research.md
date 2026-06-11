# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac_msg.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac_msg.h`
- Purpose: declares tracepoints for formatted message logging under trace system `brcmsmac_msg`.
- Important symbols/config: `DECLARE_EVENT_CLASS(brcms_msg_event)` plus concrete events `brcms_info`, `brcms_warn`, `brcms_err`, `brcms_crit`; `TRACE_EVENT(brcms_dbg)` captures debug level, function, and formatted message.
- Dependencies/integration: pairs directly with wrapper functions in `debug.c`.
- Risks: uses varargs-format tracing helpers and suppresses a GCC warning locally; trace message size/format affects overhead.
- Study notes: this is the bridge that mirrors printk-style messages into tracepoints.
