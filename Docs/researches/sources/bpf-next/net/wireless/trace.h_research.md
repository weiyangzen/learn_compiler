# Research: sources/bpf-next/net/wireless/trace.h

Source group: `group-004157-893af851014e`
Grouped report: `Docs/researches/groups/group-004157-893af851014e_research.md`

## `sources/bpf-next/net/wireless/trace.h`

- Purpose: tracepoint definition header for the `cfg80211` trace system. It instruments wiphy workqueue activity, `rdev->ops` driver entrypoints, and many cfg80211 exported-event paths so ftrace/perf can observe wireless control-plane behavior without changing call sites.
- Important symbols/configuration: reusable field/assign/print helper macros such as `WIPHY_ENTRY`, `WDEV_ENTRY`, `NETDEV_ENTRY`, `MAC_ENTRY`, `CHAN_ENTRY`, `CHAN_DEF_ENTRY`, `MESH_CFG_ENTRY`, `SINFO_ENTRY`, `QOS_MAP_ENTRY`; shared event classes via `DECLARE_EVENT_CLASS`; hundreds of `TRACE_EVENT`/`DEFINE_EVENT` instances; `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` and `<trace/define_trace.h>` complete the trace code generation pattern.
- Dependencies: `linux/tracepoint.h`, `linux/rtnetlink.h`, `linux/etherdevice.h`, `net/cfg80211.h`, and local `core.h`. The file is tightly coupled to cfg80211/mac80211 struct layouts and enum values because trace payloads directly copy fields from many request/result structs.
- Integration role: this is ABI/tooling-relevant kernel instrumentation rather than runtime policy. Driver wrappers and cfg80211 core code can emit these events for debugging, regression analysis, and performance studies; the event-class pattern keeps related probes structurally consistent.
- Risks: the file logs security-sensitive material in multiple places, including PMKs, FILS/FT/OWE IEs, management frames, scan IEs, TDLS payload bytes, and peer MACs. Anyone studying production behavior should treat trace enablement as a data-exposure decision, not just a diagnostics toggle.
- Risks: maintenance burden is high because the file mirrors many evolving cfg80211 APIs. Visible syntax fragility exists too: `rdev_add_nan_func` assigns `__entry->cookie = func->cookie` without a trailing semicolon, and `rdev_set_radar_background` uses `CHAN_DEF_ASSIGN(chandef)` without a visible terminating semicolon inside `TP_fast_assign`, both of which are worth checking against actual preprocessing/build results.
- Study notes: most probes only print summary fields even when they capture full dynamic arrays, so trace consumers may need raw event decoding rather than relying on `TP_printk`. The helper macros also normalize null handling, e.g. zeroing MAC/channel fields when inputs are absent.
