# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_trace.h

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_trace.h`
Purpose: trace event definition header for MT792x low-power state events.

Important symbols/configuration: declares `TRACE_EVENT(lp_event)` carrying wiphy name plus `lp_state`, with formatted output of `"lp ready"` vs `"lp not ready"`.

Dependencies/integration: depends on `mt792x.h` for device typing and `mt76_hw(dev)->wiphy` naming. Included by the trace instantiation unit and any callers.

Risks/study notes: only one tracepoint is defined here, so trace coverage in this subset is very narrow.
