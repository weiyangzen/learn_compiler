# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mt7615_trace.h

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mt7615_trace.h`
- Purpose: declares a tracepoint class and event for MT7615 token-related MAC TX free activity.
- Important symbols: `DECLARE_EVENT_CLASS(dev_token)` captures `wiphy_name` and `token`; `DEFINE_EVENT(dev_token, mac_tx_free, ...)` instantiates the concrete event.
- Dependencies: pulls in `<linux/tracepoint.h>` and `mt7615.h`; uses `mt76_hw(dev)->wiphy` naming to associate events with the device.
- Integration role: paired with `trace.c` to emit dynamic tracepoints for debugging token lifecycle/freeing.
- Risks: tracepoint schemas are ABI-like for tooling; field renames or type changes break consumers.
- Study notes: lightweight file; useful mainly when correlating TX token handling with reset or completion paths.
