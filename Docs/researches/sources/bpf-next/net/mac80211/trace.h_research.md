# Research: sources/bpf-next/net/mac80211/trace.h

Source group: `group-004096-0a8cff121c31`
Grouped report: `Docs/researches/groups/group-004096-0a8cff121c31_research.md`

## `sources/bpf-next/net/mac80211/trace.h`
- Purpose: Main mac80211 tracepoint definition header, covering driver callbacks, driver-invoked API calls, and selected internal events.
- Important symbols/configuration: Core field/print helper macros include `LOCAL_*`, `STA_*`, `VIF_*`, `__CHANDEF_*`, `CHANCTX_*`, `KEY_*`, and `AMPDU_ACTION_*`. `TRACE_SYSTEM` is `mac80211`, and the usual multi-read guard plus `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` trailer make it consumable by the trace infrastructure.
- Dependencies: `linux/tracepoint.h`, public `net/mac80211.h`, and internal `ieee80211_i.h`. Many event layouts depend directly on mac80211 internal structs such as `ieee80211_local`, `ieee80211_sub_if_data`, `ieee80211_chanctx`, `ieee80211_bss_conf`, `txq_info`, and more.
- Integration role: Provides a large instrumentation surface for driver operations (`drv_*` events such as config, keying, scan, channel switch, TWT, NAN, link changes), API callbacks (`api_*` events), and internal queue/control flow (`wake_queue`, `stop_queue`). The macros normalize how common objects are encoded into trace records.
- ABI/binary-tooling relevance: Although tracepoints are not a stable UAPI in the same sense as netlink, the event field layout and names are effectively tooling-facing ABI for tracing consumers, perf, and BPF programs attached to these tracepoints.
- Risks: Very macro-dense and tightly coupled to structure fields, so internal struct refactors can silently break trace compilation or change event semantics. Some `TP_printk` strings include trailing newlines, and event volume can be high. The `drv_switch_vif_chanctx` dynamic-array packing is especially worth reading carefully because it serializes a custom packed structure.
- Study notes: Best approached in layers: first understand the common field macros, then the event classes (`DECLARE_EVENT_CLASS`), then the individual `TRACE_EVENT`/`DEFINE_EVENT` instances. The file is primarily schema, not runtime logic.
