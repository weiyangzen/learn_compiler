# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/cache.json

Source group: `group-004494-d11a769155bf`
Grouped report: `Docs/researches/groups/group-004494-d11a769155bf_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/cache.json`
Purpose: large Ice Lake Xeon cache/memory hierarchy event catalog for perf, covering snoops, L1/L2/L3 behavior, retired memory instructions, offcore responses, offcore requests, and software prefetch activity.

Important symbols/configuration:
- Core cache events use conventional fields: `EventCode`, `UMask`, optional `CounterMask`, `EdgeDetect`, `Data_LA`, `Deprecated`.
- Offcore-response (`OCR.*`) events are the most configuration-heavy: they pair `EventCode: "0xB7, 0xBB"` with `MSRIndex: "0x1a6,0x1a7"` and event-specific `MSRValue` filters. These are ABI/tooling-relevant because they require extra MSR programming beyond basic event select/umask.
- Counter availability differs by event class: many core events use counters `0..3`; `LONGEST_LAT_CACHE.*`, `MEM_*`, and `FRONTEND_RETIRED`-style families here allow `0..7`.
- Deprecated aliases are explicit, e.g. `MEM_LOAD_L3_HIT_RETIRED.XSNP_HIT` and `.XSNP_HITM`.

Dependencies:
- Parsed by perf’s PMU-events infrastructure and ultimately emitted as model-specific aliases.
- Depends on x86 offcore-response MSR programming support for `OCR.*`.
- Relies on CPU-specific semantics such as SNC, PMM/Optane tiers, snoop forwarding states, and `Data_LA` load-latency/address capabilities.

Integration role:
- This file is the main cache/memory observability surface for `icelakex`, spanning:
  - coherence/snoop responses (`CORE_SNOOP_RESPONSE.*`)
  - L1/L2 occupancy, fills, replacements, stalls (`L1D_*`, `L2_*`)
  - LLC reference/miss summaries (`LONGEST_LAT_CACHE.*`)
  - retired memory-source attribution (`MEM_LOAD_*`, `MEM_INST_*`, `MEM_LOAD_MISC_*`)
  - detailed offcore source filtering (`OCR.*`)
  - request volume and outstanding-latency denominators (`OFFCORE_REQUESTS*`)
  - lock/prefetch execution events (`SQ_MISC.*`, `SW_PREFETCH_ACCESS.*`)

Risks:
- `OCR.*` events are easy to misuse because correctness depends on multi-register programming; losing `MSRIndex/MSRValue` would silently change meaning.
- Some descriptions distinguish socket-local, remote, SNC-local, SNC-distant, PMM, DRAM, and snoop-forward cases; these categories are overlapping enough that naïve aggregation may double-count conceptual buckets.
- Deprecated entries remain present for compatibility; downstream tooling should prefer the replacement names.
- Mixed counter ranges imply scheduling constraints when users combine events.
- `Data_LA: "1"` marks events with extra PEBS/load-address implications; tooling that ignores this may under-document constraints.

Study notes:
- Best studied in clusters rather than linearly: `L1D/L2`, `MEM_LOAD_RETIRED`, `MEM_LOAD_L3_*`, `OCR.*`, `OFFCORE_REQUESTS*`.
- `OFFCORE_REQUESTS_OUTSTANDING.*` plus request-count events are the visible ingredients for average uncore latency calculations.
- `OCR.READS_TO_CORE.*` is a broad aggregate family; `OCR.DEMAND_DATA_RD.*` and `OCR.DEMAND_RFO.*` are narrower slices.
- PMM/Optane-aware aliases make this file materially different from older Intel server PMU tables.
