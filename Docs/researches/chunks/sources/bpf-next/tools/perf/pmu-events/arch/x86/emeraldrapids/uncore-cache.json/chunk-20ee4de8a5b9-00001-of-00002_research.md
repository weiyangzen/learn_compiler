## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-cache.json`

This chunk is a partial JSON PMU event table for Intel Emerald Rapids uncore cache/CHA events. It defines `perf` event metadata for the `CHA` unit, mostly package-scoped counters (`"PerPkg": "1"`) with hardware encodings in `EventCode`, `UMask`, and occasionally `PortMask`.

Important fields visible here are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `BriefDescription`, `PublicDescription`, and `Experimental`. Most events target counters `0,1,2,3`; occupancy events such as `UNC_CHA_RxC_OCCUPANCY.*` are restricted to counter `0`. Many entries are marked `"Experimental": "1"`, so downstream tooling or documentation should treat them as less stable or less validated.

The visible event families cover CHA-to-iMC bypasses, CHA clockticks, core snoops, directory lookup/update, HitME cache lookup/hit/miss/update, iMC read/write counts, LLC lookups and victims, OSB broadcasts, PMM/memory-mode/QoS events, read-credit stalls, request counts, ingress queue inserts/occupancy/reject/retry reasons, snoop responses, and extensive `UNC_CHA_TOR_INSERTS.*` filters for IA/IO traffic, hit/miss state, opcode class, local/remote target, DDR/PMM/CXL target classes, and writeback/write-combining operations.

Integration-wise, this file is data consumed by the Linux `tools/perf/pmu-events` pipeline. The event names become user-facing `perf` aliases, while encodings like `EventCode: "0x35"` plus large extended `UMask` values select hardware uncore event filters. The schema depends on perf’s PMU event JSON conventions and on the Emerald Rapids uncore PMU programming model, especially CHA filter semantics.

Risks and quirks visible in the chunk:

- The chunk ends mid-object at `UNC_CHA_TOR_INSERTS.MMCFG`, so the provided view is not a complete JSON document.
- Several event variants intentionally omit `UMask` even when descriptions discuss required masks or filters, for example `*_F`, `DDR`, `HIT`, `MISS`, `ISOC`, `LOCAL_TGT`, and `MATCH_OPC`. These likely require special handling or user-supplied filters.
- `UNC_CHA_LLC_LOOKUP.*` descriptions repeatedly warn that a state mask must be selected or the event may count nothing; this is an important study point for using these aliases correctly.
- Extended `UMask` values exceed ordinary 8-bit masks, especially `TOR_INSERTS` and CXL-related events, so parsers must preserve full integer width from strings.
- Some descriptions appear copy-pasted or potentially inconsistent, such as `IO_PCIRDCUR_LOCAL` saying “remote socket” and `IO_PCIRDCUR_REMOTE` saying “local socket” in the visible text.
- Duplicate or near-duplicate semantic aliases exist, such as `TOTAL_E` and `E_STATE`, or `TOTAL_M` and `M_STATE`, sharing encodings.

Study notes: understand `CHA` as the uncore caching/home-agent block, `TOR` as transaction outstanding request tracking, `RxC` queues as ingress/retry/reject paths, and `LLC_LOOKUP` masks as combined request/state filters rather than simple event subtypes. For perf usage, always verify whether an alias is a fully programmed event or a filter template requiring additional mask/filter bits.
