# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-cache.json

Source group: `group-004487-a2c77989399a`
Grouped report: `Docs/researches/groups/group-004487-a2c77989399a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-cache.json`

Purpose: very large uncore cache/home-agent PMU table for Granite Rapids. It defines events for CHA/CHACMS units, LLC lookups/victims, snoop filter activity, directory traffic, distress/throttle signals, request classes, TOR inserts, and TOR occupancy, including many local/remote and DDR/PMM/CXL splits.

Important symbols/configuration:
- Uncore-specific schema adds `Unit` and `PerPkg`; many events also use `PortMask` or extremely wide `UMask` values that encode compound filters.
- Units visible here:
  - `CHACMS` for CMS-attached CHA support logic.
  - `CHA` for cache/home-agent events.
- Major event families:
  - `UNC_CHA_LLC_LOOKUP.*`: lookup classification by request type, locality, hit/miss, read/prefetch/RFO/write, remote snoops.
  - `UNC_CHA_LLC_VICTIMS.*`: victimized lines by locality and coherence state.
  - `UNC_CHA_REQUESTS.*`: read/write/INVITOE request volumes split local vs remote.
  - `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*`: extremely detailed transaction tracking and residency for IA, IO, remote traffic, opcode classes, hit/miss, locality, DDR/PMM/CXL targets.
  - `UNC_CHA_REMOTE_SF.*`, `UNC_CHA_SF_EVICTION.*`, `UNC_CHA_DIR_*`: snoop-filter and directory behavior.
  - `UNC_CHA_DISTRESS_ASSERTED.*` and related CMS events: congestion/throttling signals.
- Several entries are marked `Experimental: "1"`, signaling unstable or not fully validated interfaces.
- The same logical filters often appear in both insert and occupancy forms with identical `UMask` values but different `EventCode` (`0x35` vs `0x36`), implying count-vs-residency duals.

Dependencies:
- Depends on perf uncore PMU support for per-package aggregation and unit scoping.
- Depends on consumers understanding that these `UMask` values are not simple 8-bit masks; many are composite filter encodings over opcode/source/home/hit/memory-type dimensions.
- Event meaning is tightly coupled to CHA/TOR/CXL/DDR/PMM hardware taxonomy.

Integration role:
- This file is the main uncore cache/coherency telemetry source for Granite Rapids.
- It bridges core-generated traffic, IO traffic, remote-socket traffic, and CXL-attached memory behavior into a unified PMU vocabulary.
- The TOR insert/occupancy pairing supports both throughput and queue-pressure analysis at the home-agent level.

Risks:
- The file is highly filter-dense; small changes to a hex `UMask` can completely change the selected traffic class.
- Many event names differ only by one qualifier (`LOCAL`, `REMOTE`, `DDR`, `PMM`, `CXL_ACC`, `HIT`, `MISS`), making copy/paste or selection mistakes likely.
- `Experimental` markers suggest some events may change or may need cautious validation before using them in stable tooling.
- Occupancy events are restricted to counter `0` in many cases, which creates multiplexing pressure for complex studies.

Study notes:
- Best read as a taxonomy:
  1. unit-level clocks/distress,
  2. LLC lookup/victim/request summaries,
  3. snoop filter/directory details,
  4. TOR inserts,
  5. TOR occupancy mirrors.
- The insert/occupancy symmetry is the key structural pattern in the file.
- CXL coverage is embedded inside CHA traffic classification, not isolated to a separate unit here.
