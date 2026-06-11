# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/uncore-cache.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/uncore-cache.json`
Defines package-level uncore cache-box (`CBOX`) events for LLC lookup states, cross-snoop responses, and the uncore fixed socket clock. It models MESI-state outcomes and snoop traffic seen by the LLC slices.

Important symbols are `Unit: "CBOX"` or `"cbox_0"`, `PerPkg: 1`, two-counter availability for most CBOX events, and event families `UNC_CBO_CACHE_LOOKUP.*`, `UNC_CBO_XSNP_RESPONSE.*`, and `UNC_CLOCK.SOCKET`. The MESI/state-specific naming encodes the coherence outcome in the event name rather than in extra metadata.

Integration role is twofold: direct uncore profiling, and support for metrics such as `tma_info_system_socket_clks`/`UNCORE_FREQ` in [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json).

Risks are platform scope and aggregation. These are per-package uncore events, not per-thread core events, so mixing them with core counters requires careful normalization. Study notes: read the file as coherence-state visibility for LLC slices rather than generic “cache misses”.
