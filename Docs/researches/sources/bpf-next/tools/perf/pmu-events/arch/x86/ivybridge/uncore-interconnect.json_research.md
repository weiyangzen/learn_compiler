# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/uncore-interconnect.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/uncore-interconnect.json`
- Purpose: uncore arbiter/interconnect counters for request occupancy, request volume, coherency tracker pressure, and socket clocking.
- Important symbols/configuration: `Unit: "ARB"` events expose occupancy-style counters (`UNC_ARB_*_OCCUPANCY.*`) and allocation counters (`UNC_ARB_*_REQUESTS.*`), with `CounterMask` used to derive thresholded cycle counts.
- Dependencies: derived bandwidth/latency/socket-frequency metrics can use these events directly or alongside memory-controller counters from elsewhere.
- Integration role: gives the package-level queueing/backpressure view between LLC/requesters and memory-controller return paths; useful when core events show offcore stalls but not why the socket fabric is saturated.
- Risks: occupancy counters accumulate weighted outstanding requests, not plain cycles, so they are easy to misread unless normalized against time or request counts.
- Study notes: `UNC_CLOCK.SOCKET` is especially important because it supplies an uncore clock basis for frequency-style formulas.
