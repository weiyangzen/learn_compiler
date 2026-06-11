# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-cxl.json

Source group: `group-004481-fe76773f032f`
Grouped report: `Docs/researches/groups/group-004481-fe76773f032f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-cxl.json`

This file is a data-only PMU event catalog for Emerald Rapids uncore CXL blocks. It defines perf-visible event aliases and raw encodings for two units, `CXLCM` and `CXLDP`, using the standard `pmu-events` JSON shape: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, optional `Experimental`, and `BriefDescription`.

Important symbols and configuration:
- `Unit` splits the table into `CXLCM` and `CXLDP`, which appear to represent different uncore CXL monitoring domains.
- `PerPkg: "1"` is set everywhere, so these events are package-scoped rather than per-core.
- `Counter` constrains which hardware counters can program each event. `CXLCM` transmit-side events mostly use counters `0-3`, receive-side events mostly use `4-7`; `CXLDP` events here use `0-3`.
- `EventCode` + `UMask` form the real hardware selector. Repeated `EventCode` values with different `UMask`s define subevents under one functional group.
- Major event families visible here:
  - `*_CLOCKTICKS` for baseline cycle/tick counting.
  - `*_AGF_INSERTS.*` for allocation/queue insert activity.
  - `*_FLITS.*` for flit classification and volume.
  - `*_MISC.*` for protocol/error conditions such as `CRC_ERRORS`, `INIT`, `LLCRD`, `RETRY`.
  - `*_PACK_BUF_{INSERTS,NE,FULL}.*` for packing-buffer occupancy, pressure, and insert counts.

Dependencies and integration role:
- This file depends on the `tools/perf/pmu-events` JSON conventions and on matching hardware PMU encodings for Emerald Rapids CXL uncore units.
- Its integration role is declarative: perf tooling can ingest these entries to expose named events instead of requiring raw `event=...,umask=...` programming.
- Because this is architecture- and platform-specific data, correctness depends on exact alignment with the CPU’s uncore PMU documentation and whatever generator/parser consumes this JSON.

Risks and sharp edges visible in the data:
- Many entries are marked `Experimental: "1"`, signaling unstable or not-yet-fully-validated exposure.
- Counter availability is narrow and asymmetric across groups; users can easily hit scheduling/multiplexing limits if they request too many events from the same subset.
- Several description/name pairs look inconsistent or typo-prone, for example:
  - `CACHE_REQ1` described as cache response allocation.
  - `CACHE_RSP0` / `CACHE_RSP1` descriptions do not always match the suffixes cleanly.
  - Repeated `Mem Rxx` wording suggests transcription issues.
- Since this is plain JSON with repeated structure and many near-duplicate records, copy/paste errors in `UMask`, description text, or counter masks are a realistic maintenance risk.

Study notes:
- Read this as a lookup table, not executable logic.
- For understanding the hardware model, group by `Unit`, then by shared `EventCode`; that reveals which behaviors are alternative masks on the same counter source.
- `CLOCKTICKS` entries are useful normalization baselines when comparing activity or occupancy-style counts.
- The most semantically rich parts are the `FLITS`, `AGF_INSERTS`, and `PACK_BUF_*` families, which together suggest coverage of link traffic, queue admission, and backpressure.
