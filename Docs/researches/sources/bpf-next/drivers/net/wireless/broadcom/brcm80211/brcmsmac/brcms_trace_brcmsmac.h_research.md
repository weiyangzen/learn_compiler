# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac.h`
- Purpose: declares tracepoints for timer, DPC, and MAC interrupt status events under trace system `brcmsmac`.
- Important symbols/config: `TRACE_EVENT(brcms_timer)`, `TRACE_EVENT(brcms_dpc)`, and `TRACE_EVENT(brcms_macintstatus)`.
- Dependencies/integration: consumed through `brcms_trace_events.h`; `define_trace.h` inclusion is gated by `CONFIG_BRCM_TRACING`.
- Risks: trace format becomes part of tooling expectations once enabled.
- Study notes: these are operational tracing hooks, not normal logging.
